# hello-elves-wunderland

Public language-learning app hosted on GitHub Pages with Supabase authentication.

## Supabase setup

1. In Supabase, open **SQL Editor**, paste and run `supabase-setup.sql`.
2. Sign up once using the email that will own the site (or use its existing account).
3. In SQL Editor, replace `YOUR_ADMIN_EMAIL` in the commented bootstrap query at the end of `supabase-setup.sql`, remove the comment markers, and run it once. This approves the first account and grants it admin access.
4. Add the GitHub Pages URL (`https://thuyphamht08-lab.github.io/hello-elves-wunderland/`) to Supabase **Authentication → URL Configuration → Redirect URLs**.
5. Keep the project's **anon/public key** in `supabase-config.js`. Never put a `service_role` key in this static website.

New signups are held for admin approval. Approved users can sync their own progress. Admins can approve accounts and publish shared custom vocabulary, grammar, articles, and site metadata with version notes from the account panel. Changes to built-in content and application code are still deployed through GitHub Pages.

## Google Search

The site includes a sitemap at `https://thuyphamht08-lab.github.io/hello-elves-wunderland/sitemap.xml`. Add the URL-prefix property `https://thuyphamht08-lab.github.io/hello-elves-wunderland/` in Google Search Console, verify ownership using Google's HTML tag or HTML file method, submit the sitemap, and request indexing for the homepage. Google decides when and how prominently to show the site.
