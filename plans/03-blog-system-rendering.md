# Plan 3: Blog System & Public Rendering

**Priority: HIGH - User-Facing Feature**  
**Complexity: MEDIUM**  
**Estimated Effort: 2-3 days**

## Overview

Create a beautiful blog interface that displays all generated gist apps in reverse chronological order. Each user gets their own `/blog` route that serves as a public portfolio/blog of their gists. The blog should be shareable, SEO-friendly, and feel like a professional content site.

---

## Challenges & Tricky Parts

### 1. Public vs Private Gist Handling
- **Challenge**: Respecting gist visibility while creating shareable blog
- **Solution**: Only show public gists by default, with opt-in for private blog access
- **Key consideration**: Privacy settings and access control

### 2. Dynamic Routing for User Blogs
- **Challenge**: Each user needs unique blog URL (e.g., `/blog/@username` or `/u/username/blog`)
- **Solution**: Use TanStack Router with dynamic parameters
- **Key consideration**: SEO and social media preview cards

### 3. Content Security Policy (CSP)
- **Challenge**: Rendering AI-generated HTML safely without breaking features
- **Solution**: Proper CSP headers and iframe sandboxing for untrusted HTML
- **Key consideration**: Allow Tailwind CSS but block dangerous scripts

### 4. Performance with Many Gists
- **Challenge**: Loading hundreds of generated HTML apps in one page
- **Solution**: Implement virtual scrolling and lazy loading
- **Key consideration**: Initial page load time and SEO implications

---

## Implementation Steps

### Phase 1: Blog Data Layer (Day 1)

#### 1.1 Blog Fetching Tools

```typescript
// server/tools/blog.ts

/**
 * Blog tools for fetching and displaying public gist collections.
 * 
 * Handles public/private filtering, pagination, and SEO metadata.
 */

import { createTool } from "@deco/workers-runtime/mastra";
import { z } from "zod";
import type { Env } from "../main.ts";
import { getDb } from "../db.ts";
import { eq, desc, and, isNotNull } from "drizzle-orm";
import { gistsTable, usersTable, blogSettingsTable } from "../schema.ts";

export const createGetUserBlogTool = (env: Env) =>
  createTool({
    id: "GET_USER_BLOG",
    description: "Fetches all generated gist apps for a user's blog",
    inputSchema: z.object({
      username: z.string(),
      page: z.number().optional().default(1),
      pageSize: z.number().optional().default(10),
      includePrivate: z.boolean().optional().default(false),
      viewerUserId: z.number().optional(), // For checking access to private blogs
    }),
    outputSchema: z.object({
      user: z.object({
        username: z.string(),
        avatarUrl: z.string().nullable(),
        blogTitle: z.string(),
        blogDescription: z.string().nullable(),
      }),
      posts: z.array(
        z.object({
          id: z.number(),
          gistId: z.string(),
          title: z.string(), // Description or first filename
          html: z.string(),
          metadata: z.any(),
          createdAt: z.date(),
          updatedAt: z.date(),
          htmlUrl: z.string(),
          isPublic: z.boolean(),
        })
      ),
      pagination: z.object({
        currentPage: z.number(),
        pageSize: z.number(),
        totalPages: z.number(),
        totalPosts: z.number(),
      }),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      // Find user by username
      const user = await db
        .select()
        .from(usersTable)
        .where(eq(usersTable.githubUsername, context.username))
        .limit(1);

      if (user.length === 0) {
        throw new Error("User not found");
      }

      const userData = user[0];

      // Get blog settings
      const blogSettings = await db
        .select()
        .from(blogSettingsTable)
        .where(eq(blogSettingsTable.userId, userData.id))
        .limit(1);

      const settings = blogSettings.length > 0 ? blogSettings[0] : null;

      // Check if viewer has access to private blog
      const canViewPrivate =
        context.includePrivate &&
        context.viewerUserId === userData.id &&
        settings?.allowPrivateAccess;

      // Build query conditions
      const conditions = [
        eq(gistsTable.userId, userData.id),
        isNotNull(gistsTable.generatedHtml), // Only show generated apps
      ];

      if (!canViewPrivate) {
        conditions.push(eq(gistsTable.isPublic, 1)); // Only public gists
      }

      // Count total posts
      const totalPosts = await db
        .select()
        .from(gistsTable)
        .where(and(...conditions));

      const totalCount = totalPosts.length;
      const totalPages = Math.ceil(totalCount / context.pageSize);

      // Fetch paginated posts
      const offset = (context.page - 1) * context.pageSize;

      const posts = await db
        .select({
          id: gistsTable.id,
          gistId: gistsTable.gistId,
          description: gistsTable.description,
          generatedHtml: gistsTable.generatedHtml,
          generatedMetadata: gistsTable.generatedMetadata,
          createdAt: gistsTable.createdAt,
          updatedAt: gistsTable.updatedAt,
          htmlUrl: gistsTable.htmlUrl,
          isPublic: gistsTable.isPublic,
          files: gistsTable.files,
        })
        .from(gistsTable)
        .where(and(...conditions))
        .orderBy(desc(gistsTable.createdAt))
        .limit(context.pageSize)
        .offset(offset);

      // Transform posts
      const transformedPosts = posts.map((post) => {
        const files = JSON.parse(post.files);
        const firstFilename = Object.keys(files)[0] || "Untitled";
        const title = post.description || firstFilename;

        return {
          id: post.id,
          gistId: post.gistId,
          title,
          html: post.generatedHtml || "",
          metadata: post.generatedMetadata
            ? JSON.parse(post.generatedMetadata)
            : null,
          createdAt: new Date(post.createdAt),
          updatedAt: new Date(post.updatedAt),
          htmlUrl: post.htmlUrl,
          isPublic: post.isPublic === 1,
        };
      });

      return {
        user: {
          username: userData.githubUsername || "",
          avatarUrl: userData.githubAvatarUrl,
          blogTitle: settings?.blogTitle || `${userData.githubUsername}'s Gists`,
          blogDescription: settings?.blogDescription || null,
        },
        posts: transformedPosts,
        pagination: {
          currentPage: context.page,
          pageSize: context.pageSize,
          totalPages,
          totalPosts: totalCount,
        },
      };
    },
  });

export const createGetSingleGistPostTool = (env: Env) =>
  createTool({
    id: "GET_SINGLE_GIST_POST",
    description: "Fetches a single gist post for detailed view",
    inputSchema: z.object({
      username: z.string(),
      gistId: z.string(),
      viewerUserId: z.number().optional(),
    }),
    outputSchema: z.object({
      post: z.object({
        id: z.number(),
        gistId: z.string(),
        title: z.string(),
        html: z.string(),
        metadata: z.any(),
        createdAt: z.date(),
        updatedAt: z.date(),
        htmlUrl: z.string(),
        isPublic: z.boolean(),
        files: z.array(
          z.object({
            filename: z.string(),
            language: z.string().nullable(),
          })
        ),
      }),
      user: z.object({
        username: z.string(),
        avatarUrl: z.string().nullable(),
      }),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      // Find user
      const user = await db
        .select()
        .from(usersTable)
        .where(eq(usersTable.githubUsername, context.username))
        .limit(1);

      if (user.length === 0) {
        throw new Error("User not found");
      }

      // Find gist
      const gist = await db
        .select()
        .from(gistsTable)
        .where(
          and(
            eq(gistsTable.gistId, context.gistId),
            eq(gistsTable.userId, user[0].id)
          )
        )
        .limit(1);

      if (gist.length === 0) {
        throw new Error("Gist not found");
      }

      const gistData = gist[0];

      // Check access permission
      if (
        gistData.isPublic === 0 &&
        context.viewerUserId !== user[0].id
      ) {
        throw new Error("Access denied");
      }

      if (!gistData.generatedHtml) {
        throw new Error("App not generated for this gist");
      }

      // Parse files
      const files = JSON.parse(gistData.files);
      const fileList = Object.values(files).map((file: any) => ({
        filename: file.filename,
        language: file.language,
      }));

      const title = gistData.description || Object.keys(files)[0] || "Untitled";

      return {
        post: {
          id: gistData.id,
          gistId: gistData.gistId,
          title,
          html: gistData.generatedHtml,
          metadata: gistData.generatedMetadata
            ? JSON.parse(gistData.generatedMetadata)
            : null,
          createdAt: new Date(gistData.createdAt),
          updatedAt: new Date(gistData.updatedAt),
          htmlUrl: gistData.htmlUrl,
          isPublic: gistData.isPublic === 1,
          files: fileList,
        },
        user: {
          username: user[0].githubUsername || "",
          avatarUrl: user[0].githubAvatarUrl,
        },
      };
    },
  });

export const createUpdateBlogSettingsTool = (env: Env) =>
  createTool({
    id: "UPDATE_BLOG_SETTINGS",
    description: "Updates user's blog customization settings",
    inputSchema: z.object({
      userId: z.number(),
      blogTitle: z.string().optional(),
      blogDescription: z.string().optional(),
      customDomain: z.string().optional(),
      allowPrivateAccess: z.boolean().optional(),
      theme: z.enum(["light", "dark", "auto"]).optional(),
    }),
    outputSchema: z.object({
      success: z.boolean(),
    }),
    execute: async ({ context }) => {
      const db = await getDb(env);

      // Check if settings exist
      const existing = await db
        .select()
        .from(blogSettingsTable)
        .where(eq(blogSettingsTable.userId, context.userId))
        .limit(1);

      if (existing.length > 0) {
        // Update existing
        await db
          .update(blogSettingsTable)
          .set({
            blogTitle: context.blogTitle,
            blogDescription: context.blogDescription,
            customDomain: context.customDomain,
            allowPrivateAccess: context.allowPrivateAccess,
            theme: context.theme,
            updatedAt: new Date(),
          })
          .where(eq(blogSettingsTable.userId, context.userId));
      } else {
        // Create new
        await db.insert(blogSettingsTable).values({
          userId: context.userId,
          blogTitle: context.blogTitle || "My Gists",
          blogDescription: context.blogDescription,
          customDomain: context.customDomain,
          allowPrivateAccess: context.allowPrivateAccess || false,
          theme: context.theme || "light",
        });
      }

      return { success: true };
    },
  });

export const blogTools = [
  createGetUserBlogTool,
  createGetSingleGistPostTool,
  createUpdateBlogSettingsTool,
];
```

---

### Phase 2: Database Schema for Blog (Day 1)

```typescript
// server/schema.ts - Add blog settings table

export const blogSettingsTable = sqliteTable("blog_settings", {
  id: integer("id").primaryKey(),
  userId: integer("user_id")
    .notNull()
    .unique()
    .references(() => usersTable.id),
  blogTitle: text("blog_title").notNull().default("My Gists"),
  blogDescription: text("blog_description"),
  customDomain: text("custom_domain"),
  allowPrivateAccess: integer("allow_private_access").default(0),
  theme: text("theme").default("light"), // light, dark, auto
  createdAt: integer("created_at", { mode: "timestamp" })
    .notNull()
    .$defaultFn(() => new Date()),
  updatedAt: integer("updated_at", { mode: "timestamp" })
    .notNull()
    .$defaultFn(() => new Date()),
});
```

---

### Phase 3: Frontend Blog Routes (Day 2)

#### 3.1 Main Blog Route

```typescript
// view/src/routes/blog/$username.tsx

import { createRoute } from "@tanstack/react-router";
import { useQuery } from "@tanstack/react-query";
import { client } from "../../lib/rpc";
import { Loader2, ExternalLink } from "lucide-react";
import type { RootRoute } from "../__root";

interface BlogPost {
  id: number;
  gistId: string;
  title: string;
  html: string;
  createdAt: Date;
  updatedAt: Date;
  htmlUrl: string;
}

function BlogPage() {
  const { username } = blogRoute.useParams();
  const { page = 1 } = blogRoute.useSearch();

  const { data, isLoading, error } = useQuery({
    queryKey: ["blog", username, page],
    queryFn: () =>
      client.GET_USER_BLOG({
        username,
        page,
        pageSize: 10,
      }),
  });

  if (isLoading) {
    return (
      <div className="flex min-h-screen items-center justify-center">
        <Loader2 className="h-8 w-8 animate-spin text-slate-400" />
      </div>
    );
  }

  if (error || !data) {
    return (
      <div className="flex min-h-screen items-center justify-center">
        <div className="text-center">
          <h1 className="text-2xl font-bold text-slate-900 mb-2">
            Blog Not Found
          </h1>
          <p className="text-slate-600">
            User "{username}" doesn't exist or hasn't generated any apps yet.
          </p>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-50 to-slate-100">
      {/* Blog Header */}
      <header className="bg-white border-b border-slate-200 sticky top-0 z-10">
        <div className="max-w-6xl mx-auto px-4 py-6">
          <div className="flex items-center gap-4">
            {data.user.avatarUrl && (
              <img
                src={data.user.avatarUrl}
                alt={data.user.username}
                className="w-16 h-16 rounded-full border-2 border-slate-200"
              />
            )}
            <div>
              <h1 className="text-3xl font-bold text-slate-900">
                {data.user.blogTitle}
              </h1>
              {data.user.blogDescription && (
                <p className="text-slate-600 mt-1">
                  {data.user.blogDescription}
                </p>
              )}
              <p className="text-sm text-slate-500 mt-1">@{username}</p>
            </div>
          </div>
        </div>
      </header>

      {/* Blog Posts */}
      <main className="max-w-6xl mx-auto px-4 py-8">
        {data.posts.length === 0 ? (
          <div className="text-center py-12">
            <p className="text-slate-600 text-lg">
              No posts yet. Check back soon!
            </p>
          </div>
        ) : (
          <div className="space-y-8">
            {data.posts.map((post) => (
              <article
                key={post.id}
                className="bg-white rounded-lg shadow-sm border border-slate-200 overflow-hidden hover:shadow-md transition-shadow"
              >
                {/* Post Header */}
                <div className="px-6 py-4 border-b border-slate-100 bg-slate-50">
                  <div className="flex items-start justify-between">
                    <div>
                      <h2 className="text-2xl font-bold text-slate-900 mb-1">
                        {post.title}
                      </h2>
                      <div className="flex items-center gap-4 text-sm text-slate-500">
                        <time dateTime={post.createdAt.toISOString()}>
                          {new Date(post.createdAt).toLocaleDateString(
                            "en-US",
                            {
                              year: "numeric",
                              month: "long",
                              day: "numeric",
                            }
                          )}
                        </time>
                        {post.metadata?.primaryLanguage && (
                          <span className="px-2 py-1 bg-blue-100 text-blue-700 rounded text-xs font-medium">
                            {post.metadata.primaryLanguage}
                          </span>
                        )}
                      </div>
                    </div>
                    <a
                      href={post.htmlUrl}
                      target="_blank"
                      rel="noopener noreferrer"
                      className="text-slate-500 hover:text-slate-700 transition"
                    >
                      <ExternalLink className="h-5 w-5" />
                    </a>
                  </div>
                </div>

                {/* Generated HTML Content */}
                <div
                  className="prose prose-slate max-w-none p-6"
                  dangerouslySetInnerHTML={{ __html: post.html }}
                />
              </article>
            ))}
          </div>
        )}

        {/* Pagination */}
        {data.pagination.totalPages > 1 && (
          <div className="flex justify-center gap-2 mt-12">
            {Array.from({ length: data.pagination.totalPages }, (_, i) => (
              <button
                key={i + 1}
                onClick={() => {
                  // Navigate to page
                  window.scrollTo({ top: 0, behavior: "smooth" });
                }}
                className={`px-4 py-2 rounded ${
                  page === i + 1
                    ? "bg-blue-500 text-white"
                    : "bg-white text-slate-700 hover:bg-slate-100"
                } border border-slate-200 transition`}
              >
                {i + 1}
              </button>
            ))}
          </div>
        )}
      </main>

      {/* Footer */}
      <footer className="bg-white border-t border-slate-200 mt-16">
        <div className="max-w-6xl mx-auto px-4 py-8 text-center text-slate-600">
          <p>
            Powered by{" "}
            <a
              href="/"
              className="text-blue-500 hover:text-blue-600 font-semibold"
            >
              Gistify
            </a>
          </p>
        </div>
      </footer>
    </div>
  );
}

export const blogRoute = (parentRoute: RootRoute) =>
  createRoute({
    path: "/blog/$username",
    component: BlogPage,
    getParentRoute: () => parentRoute,
    validateSearch: (search: Record<string, unknown>) => {
      return {
        page: Number(search.page) || 1,
      };
    },
  });

export default blogRoute;
```

#### 3.2 Single Post Route

```typescript
// view/src/routes/blog/$username/gist/$gistId.tsx

import { createRoute } from "@tanstack/react-router";
import { useQuery } from "@tanstack/react-query";
import { client } from "../../../../lib/rpc";
import { Loader2, ArrowLeft, ExternalLink } from "lucide-react";
import { Link } from "@tanstack/react-router";
import type { RootRoute } from "../../../__root";

function SingleGistPostPage() {
  const { username, gistId } = singlePostRoute.useParams();

  const { data, isLoading, error } = useQuery({
    queryKey: ["gistPost", username, gistId],
    queryFn: () =>
      client.GET_SINGLE_GIST_POST({
        username,
        gistId,
      }),
  });

  if (isLoading) {
    return (
      <div className="flex min-h-screen items-center justify-center">
        <Loader2 className="h-8 w-8 animate-spin text-slate-400" />
      </div>
    );
  }

  if (error || !data) {
    return (
      <div className="flex min-h-screen items-center justify-center">
        <div className="text-center">
          <h1 className="text-2xl font-bold text-slate-900 mb-2">
            Post Not Found
          </h1>
          <p className="text-slate-600">
            This gist doesn't exist or hasn't been generated yet.
          </p>
          <Link
            to="/blog/$username"
            params={{ username }}
            className="mt-4 inline-flex items-center text-blue-500 hover:text-blue-600"
          >
            <ArrowLeft className="h-4 w-4 mr-2" />
            Back to blog
          </Link>
        </div>
      </div>
    );
  }

  const { post, user } = data;

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-50 to-slate-100">
      {/* Navigation */}
      <nav className="bg-white border-b border-slate-200">
        <div className="max-w-4xl mx-auto px-4 py-4">
          <Link
            to="/blog/$username"
            params={{ username }}
            className="inline-flex items-center text-slate-600 hover:text-slate-900 transition"
          >
            <ArrowLeft className="h-4 w-4 mr-2" />
            Back to {username}'s blog
          </Link>
        </div>
      </nav>

      {/* Post Content */}
      <main className="max-w-4xl mx-auto px-4 py-8">
        <article className="bg-white rounded-lg shadow-sm border border-slate-200">
          {/* Post Header */}
          <header className="px-8 py-6 border-b border-slate-100">
            <h1 className="text-4xl font-bold text-slate-900 mb-4">
              {post.title}
            </h1>
            <div className="flex items-center gap-6 text-sm text-slate-600">
              <div className="flex items-center gap-2">
                {user.avatarUrl && (
                  <img
                    src={user.avatarUrl}
                    alt={user.username}
                    className="w-8 h-8 rounded-full"
                  />
                )}
                <span>@{username}</span>
              </div>
              <time dateTime={post.createdAt.toISOString()}>
                {new Date(post.createdAt).toLocaleDateString("en-US", {
                  year: "numeric",
                  month: "long",
                  day: "numeric",
                })}
              </time>
              <a
                href={post.htmlUrl}
                target="_blank"
                rel="noopener noreferrer"
                className="flex items-center gap-1 text-blue-500 hover:text-blue-600"
              >
                View on GitHub
                <ExternalLink className="h-4 w-4" />
              </a>
            </div>
          </header>

          {/* Generated HTML Content */}
          <div
            className="prose prose-slate max-w-none p-8"
            dangerouslySetInnerHTML={{ __html: post.html }}
          />

          {/* Post Footer */}
          <footer className="px-8 py-4 border-t border-slate-100 bg-slate-50">
            <div className="flex flex-wrap gap-2">
              {post.files.map((file) => (
                <span
                  key={file.filename}
                  className="px-3 py-1 bg-slate-200 text-slate-700 rounded-full text-sm"
                >
                  {file.filename}
                </span>
              ))}
            </div>
          </footer>
        </article>
      </main>
    </div>
  );
}

export const singlePostRoute = (parentRoute: RootRoute) =>
  createRoute({
    path: "/blog/$username/gist/$gistId",
    component: SingleGistPostPage,
    getParentRoute: () => parentRoute,
  });

export default singlePostRoute;
```

---

### Phase 4: SEO & Social Sharing (Day 3)

#### 4.1 Meta Tags Component

```typescript
// view/src/components/blog-meta.tsx

import { Helmet } from "react-helmet-async";

interface BlogMetaProps {
  title: string;
  description?: string;
  imageUrl?: string;
  url: string;
  author: string;
}

export function BlogMeta({
  title,
  description,
  imageUrl,
  url,
  author,
}: BlogMetaProps) {
  const fullTitle = `${title} - Gistify`;
  const defaultDescription =
    description || `A collection of gists by ${author}`;
  const defaultImage = imageUrl || "/og-image.png";

  return (
    <Helmet>
      {/* Basic Meta Tags */}
      <title>{fullTitle}</title>
      <meta name="description" content={defaultDescription} />
      <meta name="author" content={author} />

      {/* Open Graph */}
      <meta property="og:title" content={fullTitle} />
      <meta property="og:description" content={defaultDescription} />
      <meta property="og:image" content={defaultImage} />
      <meta property="og:url" content={url} />
      <meta property="og:type" content="article" />

      {/* Twitter Card */}
      <meta name="twitter:card" content="summary_large_image" />
      <meta name="twitter:title" content={fullTitle} />
      <meta name="twitter:description" content={defaultDescription} />
      <meta name="twitter:image" content={defaultImage} />

      {/* Canonical URL */}
      <link rel="canonical" href={url} />
    </Helmet>
  );
}
```

---

## Security Implementation

### Content Security Policy

```typescript
// server/main.ts - Add CSP headers

const cspHeaders = {
  "Content-Security-Policy": [
    "default-src 'self'",
    "style-src 'self' 'unsafe-inline'", // Allow Tailwind inline styles
    "script-src 'self'", // Only allow scripts from same origin
    "img-src 'self' data: https:", // Allow images from various sources
    "font-src 'self' data:",
    "connect-src 'self'",
    "frame-ancestors 'none'", // Prevent clickjacking
  ].join("; "),
};
```

---

## Testing Strategy

### Blog System Testing

1. **Public/Private Access:**
   - [ ] Public blogs accessible without auth
   - [ ] Private gists hidden from non-owners
   - [ ] Direct gist URLs respect privacy
   - [ ] Blog settings save correctly

2. **Pagination:**
   - [ ] Pagination works correctly
   - [ ] Page navigation smooth
   - [ ] Edge cases (0 posts, 1 post, many posts)

3. **SEO:**
   - [ ] Meta tags correct for each page
   - [ ] Open Graph previews work
   - [ ] Twitter cards display properly
   - [ ] Canonical URLs set correctly

4. **Performance:**
   - [ ] Blog loads in < 3 seconds
   - [ ] Large HTML apps don't slow page
   - [ ] Lazy loading works
   - [ ] Images optimized

---

## Success Metrics

- ✅ Each user has unique blog URL
- ✅ Blog is publicly accessible and shareable
- ✅ SEO optimized (meta tags, structured data)
- ✅ Beautiful, professional design
- ✅ Mobile responsive
- ✅ Fast load times (< 3s initial load)
- ✅ Privacy settings respected
- ✅ Social media previews work

---

## Next Steps

After completing this plan:
1. Test blog with various content types
2. Optimize for SEO
3. Add RSS feed support (optional)
4. Move to Plan 4: Frontend UI & User Experience


