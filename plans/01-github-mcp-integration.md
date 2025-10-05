# Plan 1: GitHub MCP Integration & Authentication

**Priority: CRITICAL - Start Here**  
**Complexity: HIGH**  
**Estimated Effort: 3-4 days**

## Overview

This is the foundation of Gistify. We need to integrate with GitHub's API via MCP to fetch user gists, handle authentication, and keep gist data synchronized.

---

## Challenges & Tricky Parts

### 1. GitHub OAuth Flow in Deco MCP Context
- **Challenge**: Deco MCP servers run on Cloudflare Workers with unique routing constraints
- **Solution**: Use Deco's OAuth pattern with state management via Durable Objects
- **Key consideration**: Need to handle OAuth callback URLs that work with Deco's routing

### 2. MCP Integration Configuration
- **Challenge**: GitHub MCP integration needs proper scopes and webhook configuration
- **Solution**: Configure in wrangler.toml with correct integration bindings
- **Required scopes**: `gist`, `read:user`

### 3. Webhook Management for Real-time Sync
- **Challenge**: Need to detect when gists are created/updated/deleted on GitHub
- **Solution**: GitHub doesn't have gist-specific webhooks, so we need polling + manual refresh triggers
- **Alternative**: Use GitHub API polling with intelligent caching

---

## Implementation Steps

### Phase 1: GitHub MCP Setup (Day 1)

#### 1.1 Configure GitHub Integration in deco.chat

```toml
# wrangler.toml addition
[[deco.bindings]]
name = "GITHUB_MCP"
type = "mcp"
integration_id = "github"  # Need to get this from deco.chat dashboard
```

**Steps:**
1. Go to deco.chat dashboard
2. Add GitHub integration
3. Configure OAuth app:
   - Application name: "Gistify"
   - Homepage URL: Your app URL
   - Authorization callback URL: `https://your-app.deco.host/oauth/github/callback`
   - Scopes: `gist`, `read:user`
4. Copy integration ID and add to wrangler.toml
5. Run `npm run gen` to generate types

#### 1.2 Create OAuth Flow Tools

```typescript
// server/tools/github-auth.ts

/**
 * GitHub authentication tools for Gistify.
 * 
 * Handles OAuth flow, token management, and user session.
 */

import { createTool } from "@deco/workers-runtime/mastra";
import { z } from "zod";
import type { Env } from "../main.ts";
import { getDb } from "../db.ts";
import { eq } from "drizzle-orm";
import { usersTable } from "../schema.ts";

export const createGitHubAuthStartTool = (env: Env) =>
  createTool({
    id: "GITHUB_AUTH_START",
    description: "Initiates GitHub OAuth flow for gist access",
    inputSchema: z.object({
      returnUrl: z.string().optional().default("/dashboard"),
    }),
    outputSchema: z.object({
      authUrl: z.string(),
      state: z.string(),
    }),
    execute: async ({ context }) => {
      // Generate secure state for CSRF protection
      const state = crypto.randomUUID();
      
      // Store state in database with expiration
      const db = await getDb(env);
      await db.insert(oauthStatesTable).values({
        state,
        returnUrl: context.returnUrl,
        expiresAt: new Date(Date.now() + 10 * 60 * 1000), // 10 minutes
      });

      // Construct GitHub OAuth URL
      const params = new URLSearchParams({
        client_id: env.GITHUB_CLIENT_ID,
        redirect_uri: `${env.APP_URL}/oauth/github/callback`,
        scope: "gist read:user",
        state,
      });

      const authUrl = `https://github.com/login/oauth/authorize?${params}`;

      return {
        authUrl,
        state,
      };
    },
  });

export const createGitHubAuthCallbackTool = (env: Env) =>
  createTool({
    id: "GITHUB_AUTH_CALLBACK",
    description: "Handles GitHub OAuth callback and exchanges code for token",
    inputSchema: z.object({
      code: z.string(),
      state: z.string(),
    }),
    outputSchema: z.object({
      success: z.boolean(),
      userId: z.number().optional(),
      returnUrl: z.string().optional(),
      error: z.string().optional(),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      // Verify state to prevent CSRF
      const stateRecord = await db
        .select()
        .from(oauthStatesTable)
        .where(eq(oauthStatesTable.state, context.state))
        .limit(1);

      if (stateRecord.length === 0) {
        return {
          success: false,
          error: "Invalid state - possible CSRF attack",
        };
      }

      const { returnUrl, expiresAt } = stateRecord[0];

      if (new Date() > new Date(expiresAt)) {
        return {
          success: false,
          error: "State expired - please try again",
        };
      }

      // Exchange code for access token
      const tokenResponse = await fetch(
        "https://github.com/login/oauth/access_token",
        {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            Accept: "application/json",
          },
          body: JSON.stringify({
            client_id: env.GITHUB_CLIENT_ID,
            client_secret: env.GITHUB_CLIENT_SECRET,
            code: context.code,
            redirect_uri: `${env.APP_URL}/oauth/github/callback`,
          }),
        }
      );

      const tokenData = await tokenResponse.json();

      if (!tokenData.access_token) {
        return {
          success: false,
          error: "Failed to obtain access token",
        };
      }

      // Fetch user info from GitHub
      const userResponse = await fetch("https://api.github.com/user", {
        headers: {
          Authorization: `Bearer ${tokenData.access_token}`,
          Accept: "application/vnd.github.v3+json",
        },
      });

      const userData = await userResponse.json();

      // Create or update user in database
      const existingUser = await db
        .select()
        .from(usersTable)
        .where(eq(usersTable.githubId, userData.id.toString()))
        .limit(1);

      let userId: number;

      if (existingUser.length > 0) {
        // Update existing user
        const updated = await db
          .update(usersTable)
          .set({
            githubAccessToken: tokenData.access_token,
            githubUsername: userData.login,
            githubAvatarUrl: userData.avatar_url,
            updatedAt: new Date(),
          })
          .where(eq(usersTable.id, existingUser[0].id))
          .returning();

        userId = updated[0].id;
      } else {
        // Create new user
        const created = await db
          .insert(usersTable)
          .values({
            githubId: userData.id.toString(),
            githubAccessToken: tokenData.access_token,
            githubUsername: userData.login,
            githubAvatarUrl: userData.avatar_url,
          })
          .returning();

        userId = created[0].id;
      }

      // Clean up used state
      await db
        .delete(oauthStatesTable)
        .where(eq(oauthStatesTable.state, context.state));

      return {
        success: true,
        userId,
        returnUrl,
      };
    },
  });

export const createGetCurrentUserTool = (env: Env) =>
  createTool({
    id: "GET_CURRENT_USER",
    description: "Gets the current authenticated user from session",
    inputSchema: z.object({
      sessionToken: z.string(),
    }),
    outputSchema: z.object({
      user: z
        .object({
          id: z.number(),
          githubUsername: z.string().nullable(),
          githubAvatarUrl: z.string().nullable(),
          createdAt: z.date(),
        })
        .nullable(),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      // Validate session token and get user
      const session = await db
        .select()
        .from(sessionsTable)
        .where(eq(sessionsTable.token, context.sessionToken))
        .limit(1);

      if (session.length === 0 || new Date() > new Date(session[0].expiresAt)) {
        return { user: null };
      }

      const user = await db
        .select({
          id: usersTable.id,
          githubUsername: usersTable.githubUsername,
          githubAvatarUrl: usersTable.githubAvatarUrl,
          createdAt: usersTable.createdAt,
        })
        .from(usersTable)
        .where(eq(usersTable.id, session[0].userId))
        .limit(1);

      return {
        user: user.length > 0 ? user[0] : null,
      };
    },
  });

export const githubAuthTools = [
  createGitHubAuthStartTool,
  createGitHubAuthCallbackTool,
  createGetCurrentUserTool,
];
```

---

### Phase 2: Gist Fetching Tools (Day 2)

#### 2.1 Create Gist Fetching Tools

```typescript
// server/tools/github-gists.ts

/**
 * GitHub gist fetching and synchronization tools.
 */

import { createTool } from "@deco/workers-runtime/mastra";
import { z } from "zod";
import type { Env } from "../main.ts";
import { getDb } from "../db.ts";
import { eq, desc } from "drizzle-orm";
import { gistsTable, usersTable } from "../schema.ts";

const gistSchema = z.object({
  id: z.string(),
  description: z.string().nullable(),
  public: z.boolean(),
  files: z.record(
    z.object({
      filename: z.string(),
      type: z.string(),
      language: z.string().nullable(),
      raw_url: z.string(),
      size: z.number(),
    })
  ),
  created_at: z.string(),
  updated_at: z.string(),
  html_url: z.string(),
  owner: z.object({
    login: z.string(),
    avatar_url: z.string(),
  }),
});

export const createFetchUserGistsTool = (env: Env) =>
  createTool({
    id: "FETCH_USER_GISTS",
    description: "Fetches all gists for the authenticated user from GitHub",
    inputSchema: z.object({
      userId: z.number(),
      forceRefresh: z.boolean().optional().default(false),
    }),
    outputSchema: z.object({
      gists: z.array(
        z.object({
          id: z.string(),
          description: z.string().nullable(),
          isPublic: z.boolean(),
          fileCount: z.number(),
          createdAt: z.date(),
          updatedAt: z.date(),
          htmlUrl: z.string(),
          hasGeneratedApp: z.boolean(),
        })
      ),
      totalCount: z.number(),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      // Get user's GitHub access token
      const user = await db
        .select()
        .from(usersTable)
        .where(eq(usersTable.id, context.userId))
        .limit(1);

      if (user.length === 0) {
        throw new Error("User not found");
      }

      const accessToken = user[0].githubAccessToken;

      if (!accessToken) {
        throw new Error("User not authenticated with GitHub");
      }

      // Check if we should use cached data
      if (!context.forceRefresh) {
        const cachedGists = await db
          .select()
          .from(gistsTable)
          .where(eq(gistsTable.userId, context.userId))
          .orderBy(desc(gistsTable.updatedAt));

        // If we have cached data less than 5 minutes old, use it
        if (cachedGists.length > 0) {
          const lastFetch = await db
            .select()
            .from(gistSyncTable)
            .where(eq(gistSyncTable.userId, context.userId))
            .orderBy(desc(gistSyncTable.syncedAt))
            .limit(1);

          if (
            lastFetch.length > 0 &&
            Date.now() - new Date(lastFetch[0].syncedAt).getTime() < 5 * 60 * 1000
          ) {
            return {
              gists: cachedGists.map((g) => ({
                id: g.gistId,
                description: g.description,
                isPublic: g.isPublic === 1,
                fileCount: g.fileCount,
                createdAt: new Date(g.createdAt),
                updatedAt: new Date(g.updatedAt),
                htmlUrl: g.htmlUrl,
                hasGeneratedApp: !!g.generatedHtml,
              })),
              totalCount: cachedGists.length,
            };
          }
        }
      }

      // Fetch fresh data from GitHub API
      let allGists: any[] = [];
      let page = 1;
      let hasMore = true;

      while (hasMore) {
        const response = await fetch(
          `https://api.github.com/gists?per_page=100&page=${page}`,
          {
            headers: {
              Authorization: `Bearer ${accessToken}`,
              Accept: "application/vnd.github.v3+json",
              "User-Agent": "Gistify",
            },
          }
        );

        if (!response.ok) {
          throw new Error(`GitHub API error: ${response.statusText}`);
        }

        const gists = await response.json();
        allGists = allGists.concat(gists);

        hasMore = gists.length === 100;
        page++;
      }

      // Sync gists to database
      for (const gist of allGists) {
        const parsed = gistSchema.parse(gist);

        const existing = await db
          .select()
          .from(gistsTable)
          .where(eq(gistsTable.gistId, parsed.id))
          .limit(1);

        const gistData = {
          userId: context.userId,
          gistId: parsed.id,
          description: parsed.description,
          isPublic: parsed.public ? 1 : 0,
          fileCount: Object.keys(parsed.files).length,
          files: JSON.stringify(parsed.files),
          createdAt: new Date(parsed.created_at),
          updatedAt: new Date(parsed.updated_at),
          htmlUrl: parsed.html_url,
        };

        if (existing.length > 0) {
          await db
            .update(gistsTable)
            .set(gistData)
            .where(eq(gistsTable.id, existing[0].id));
        } else {
          await db.insert(gistsTable).values(gistData);
        }
      }

      // Record sync timestamp
      await db.insert(gistSyncTable).values({
        userId: context.userId,
        syncedAt: new Date(),
        gistCount: allGists.length,
      });

      // Fetch and return synced gists
      const syncedGists = await db
        .select()
        .from(gistsTable)
        .where(eq(gistsTable.userId, context.userId))
        .orderBy(desc(gistsTable.updatedAt));

      return {
        gists: syncedGists.map((g) => ({
          id: g.gistId,
          description: g.description,
          isPublic: g.isPublic === 1,
          fileCount: g.fileCount,
          createdAt: new Date(g.createdAt),
          updatedAt: new Date(g.updatedAt),
          htmlUrl: g.htmlUrl,
          hasGeneratedApp: !!g.generatedHtml,
        })),
        totalCount: syncedGists.length,
      };
    },
  });

export const createFetchGistContentTool = (env: Env) =>
  createTool({
    id: "FETCH_GIST_CONTENT",
    description: "Fetches the full content of a specific gist including file contents",
    inputSchema: z.object({
      userId: z.number(),
      gistId: z.string(),
    }),
    outputSchema: z.object({
      gistId: z.string(),
      description: z.string().nullable(),
      files: z.array(
        z.object({
          filename: z.string(),
          language: z.string().nullable(),
          content: z.string(),
          size: z.number(),
        })
      ),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      // Get user's access token
      const user = await db
        .select()
        .from(usersTable)
        .where(eq(usersTable.id, context.userId))
        .limit(1);

      if (user.length === 0 || !user[0].githubAccessToken) {
        throw new Error("User not authenticated");
      }

      // Fetch gist details from GitHub
      const response = await fetch(
        `https://api.github.com/gists/${context.gistId}`,
        {
          headers: {
            Authorization: `Bearer ${user[0].githubAccessToken}`,
            Accept: "application/vnd.github.v3+json",
            "User-Agent": "Gistify",
          },
        }
      );

      if (!response.ok) {
        throw new Error(`Failed to fetch gist: ${response.statusText}`);
      }

      const gistData = await response.json();
      const parsed = gistSchema.parse(gistData);

      // Download file contents
      const files = await Promise.all(
        Object.entries(parsed.files).map(async ([filename, file]) => {
          const contentResponse = await fetch(file.raw_url);
          const content = await contentResponse.text();

          return {
            filename: file.filename,
            language: file.language,
            content,
            size: file.size,
          };
        })
      );

      return {
        gistId: parsed.id,
        description: parsed.description,
        files,
      };
    },
  });

export const githubGistsTools = [
  createFetchUserGistsTool,
  createFetchGistContentTool,
];
```

---

### Phase 3: Session Management (Day 3)

#### 3.1 Session Tools

```typescript
// server/tools/session.ts

/**
 * Session management tools for user authentication.
 */

import { createTool } from "@deco/workers-runtime/mastra";
import { z } from "zod";
import type { Env } from "../main.ts";
import { getDb } from "../db.ts";
import { eq } from "drizzle-orm";
import { sessionsTable } from "../schema.ts";

export const createSessionTool = (env: Env) =>
  createTool({
    id: "CREATE_SESSION",
    description: "Creates a new session for authenticated user",
    inputSchema: z.object({
      userId: z.number(),
      expiresInDays: z.number().optional().default(30),
    }),
    outputSchema: z.object({
      token: z.string(),
      expiresAt: z.date(),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      const token = crypto.randomUUID();
      const expiresAt = new Date(
        Date.now() + context.expiresInDays * 24 * 60 * 60 * 1000
      );

      await db.insert(sessionsTable).values({
        userId: context.userId,
        token,
        expiresAt,
      });

      return {
        token,
        expiresAt,
      };
    },
  });

export const createValidateSessionTool = (env: Env) =>
  createTool({
    id: "VALIDATE_SESSION",
    description: "Validates a session token and returns user info",
    inputSchema: z.object({
      token: z.string(),
    }),
    outputSchema: z.object({
      valid: z.boolean(),
      userId: z.number().optional(),
      expiresAt: z.date().optional(),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      const session = await db
        .select()
        .from(sessionsTable)
        .where(eq(sessionsTable.token, context.token))
        .limit(1);

      if (session.length === 0) {
        return { valid: false };
      }

      const { userId, expiresAt } = session[0];

      if (new Date() > new Date(expiresAt)) {
        return { valid: false };
      }

      return {
        valid: true,
        userId,
        expiresAt: new Date(expiresAt),
      };
    },
  });

export const createDestroySessionTool = (env: Env) =>
  createTool({
    id: "DESTROY_SESSION",
    description: "Destroys a session (logout)",
    inputSchema: z.object({
      token: z.string(),
    }),
    outputSchema: z.object({
      success: z.boolean(),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      await db.delete(sessionsTable).where(eq(sessionsTable.token, context.token));

      return { success: true };
    },
  });

export const sessionTools = [
  createSessionTool,
  createValidateSessionTool,
  createDestroySessionTool,
];
```

---

### Phase 4: Database Schema Updates (Day 3-4)

```typescript
// server/schema.ts - Add these tables

export const oauthStatesTable = sqliteTable("oauth_states", {
  id: integer("id").primaryKey(),
  state: text("state").notNull().unique(),
  returnUrl: text("return_url").notNull(),
  expiresAt: integer("expires_at", { mode: "timestamp" }).notNull(),
  createdAt: integer("created_at", { mode: "timestamp" })
    .notNull()
    .$defaultFn(() => new Date()),
});

export const sessionsTable = sqliteTable("sessions", {
  id: integer("id").primaryKey(),
  userId: integer("user_id")
    .notNull()
    .references(() => usersTable.id),
  token: text("token").notNull().unique(),
  expiresAt: integer("expires_at", { mode: "timestamp" }).notNull(),
  createdAt: integer("created_at", { mode: "timestamp" })
    .notNull()
    .$defaultFn(() => new Date()),
});

export const gistsTable = sqliteTable("gists", {
  id: integer("id").primaryKey(),
  userId: integer("user_id")
    .notNull()
    .references(() => usersTable.id),
  gistId: text("gist_id").notNull().unique(),
  description: text("description"),
  isPublic: integer("is_public").notNull().default(1),
  fileCount: integer("file_count").notNull().default(0),
  files: text("files").notNull(), // JSON string
  createdAt: integer("created_at", { mode: "timestamp" }).notNull(),
  updatedAt: integer("updated_at", { mode: "timestamp" }).notNull(),
  htmlUrl: text("html_url").notNull(),
  generatedHtml: text("generated_html"), // AI-generated HTML app
  generatedAt: integer("generated_at", { mode: "timestamp" }),
});

export const gistSyncTable = sqliteTable("gist_syncs", {
  id: integer("id").primaryKey(),
  userId: integer("user_id")
    .notNull()
    .references(() => usersTable.id),
  syncedAt: integer("synced_at", { mode: "timestamp" }).notNull(),
  gistCount: integer("gist_count").notNull(),
});

// Update existing usersTable
export const usersTable = sqliteTable("users", {
  id: integer("id").primaryKey(),
  githubId: text("github_id").notNull().unique(),
  githubUsername: text("github_username"),
  githubAvatarUrl: text("github_avatar_url"),
  githubAccessToken: text("github_access_token"),
  createdAt: integer("created_at", { mode: "timestamp" })
    .notNull()
    .$defaultFn(() => new Date()),
  updatedAt: integer("updated_at", { mode: "timestamp" })
    .notNull()
    .$defaultFn(() => new Date()),
});
```

---

## Environment Variables Required

Add to `wrangler.toml`:

```toml
[vars]
APP_URL = "https://your-app.deco.host"  # Or local dev URL
GITHUB_CLIENT_ID = "your-github-oauth-app-client-id"

[secrets]
# Set via: wrangler secret put GITHUB_CLIENT_SECRET
# GITHUB_CLIENT_SECRET = "your-github-oauth-app-client-secret"
```

---

## Frontend Integration

### OAuth Flow Component

```typescript
// view/src/routes/connect-github.tsx
import { useEffect, useState } from "react";
import { useNavigate } from "@tanstack/react-router";
import { client } from "../lib/rpc";
import { Button } from "../components/ui/button";

export default function ConnectGitHub() {
  const [loading, setLoading] = useState(false);
  const navigate = useNavigate();

  const handleConnect = async () => {
    setLoading(true);
    try {
      const result = await client.GITHUB_AUTH_START({
        returnUrl: "/dashboard",
      });

      // Redirect to GitHub OAuth
      window.location.href = result.authUrl;
    } catch (error) {
      console.error("Failed to start OAuth flow:", error);
      setLoading(false);
    }
  };

  return (
    <div className="flex min-h-screen items-center justify-center">
      <div className="text-center">
        <h1 className="text-4xl font-bold mb-4">Connect your GitHub</h1>
        <p className="text-muted-foreground mb-8">
          Allow Gistify to access your gists
        </p>
        <Button onClick={handleConnect} disabled={loading} size="lg">
          {loading ? "Connecting..." : "Connect GitHub"}
        </Button>
      </div>
    </div>
  );
}
```

### OAuth Callback Handler

```typescript
// view/src/routes/oauth-callback.tsx
import { useEffect, useState } from "react";
import { useNavigate, useSearch } from "@tanstack/react-router";
import { client } from "../lib/rpc";

export default function OAuthCallback() {
  const [status, setStatus] = useState("Processing...");
  const navigate = useNavigate();
  const search = useSearch({ from: "/oauth/github/callback" });

  useEffect(() => {
    const handleCallback = async () => {
      try {
        const { code, state } = search;

        if (!code || !state) {
          throw new Error("Missing OAuth parameters");
        }

        const result = await client.GITHUB_AUTH_CALLBACK({
          code,
          state,
        });

        if (result.success && result.userId) {
          // Create session
          const session = await client.CREATE_SESSION({
            userId: result.userId,
          });

          // Store session token
          localStorage.setItem("session_token", session.token);

          // Redirect to return URL or dashboard
          navigate({ to: result.returnUrl || "/dashboard" });
        } else {
          throw new Error(result.error || "Authentication failed");
        }
      } catch (error) {
        console.error("OAuth callback error:", error);
        setStatus(`Error: ${error.message}`);
      }
    };

    handleCallback();
  }, [search, navigate]);

  return (
    <div className="flex min-h-screen items-center justify-center">
      <div className="text-center">
        <h2 className="text-2xl font-semibold mb-4">{status}</h2>
        <p className="text-muted-foreground">Please wait...</p>
      </div>
    </div>
  );
}
```

---

## Testing Strategy

### Manual Testing Checklist

1. **OAuth Flow**
   - [ ] Start OAuth flow redirects to GitHub
   - [ ] Callback URL works with state validation
   - [ ] User is created/updated in database
   - [ ] Session token is generated
   - [ ] Return URL redirect works

2. **Gist Fetching**
   - [ ] Fetches all user gists from GitHub API
   - [ ] Handles pagination correctly
   - [ ] Syncs to database
   - [ ] Caching works (doesn't refetch within 5 minutes)
   - [ ] Force refresh bypasses cache

3. **Session Management**
   - [ ] Session validates correctly
   - [ ] Expired sessions are rejected
   - [ ] Logout destroys session

---

## Common Pitfalls & Solutions

### Pitfall 1: OAuth Callback URL Mismatch
**Problem**: GitHub OAuth redirects fail  
**Solution**: Ensure callback URL in GitHub App settings exactly matches `${env.APP_URL}/oauth/github/callback`

### Pitfall 2: Rate Limiting
**Problem**: GitHub API rate limits (60 requests/hour unauthenticated, 5000/hour authenticated)  
**Solution**: Implement intelligent caching, batch requests, and handle 429 responses

### Pitfall 3: CSRF Attacks
**Problem**: OAuth state parameter can be exploited  
**Solution**: Generate cryptographically secure state, store with expiration, validate on callback

### Pitfall 4: Token Storage Security
**Problem**: Access tokens stored insecurely  
**Solution**: Store in database (server-side), never expose in frontend. Use session tokens for frontend.

---

## Next Steps

After completing this plan:
1. Run `npm run db:generate` to create migration files
2. Deploy to get permanent callback URL
3. Update GitHub OAuth app settings with production callback URL
4. Test full OAuth flow
5. Move to Plan 2: AI-Powered HTML Generation

---

## Success Metrics

- ✅ User can connect GitHub account
- ✅ OAuth flow completes successfully
- ✅ All user gists are fetched and stored
- ✅ Gist data syncs correctly
- ✅ Session management works reliably
- ✅ No security vulnerabilities in auth flow


