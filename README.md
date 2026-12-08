# personal-page

A tiny personal website to host on the same domain as your email address. It's plain HTML and one CSS file. There's no build step, no framework and no JavaScript.

What's included:

| File | What it is |
| --- | --- |
| `index.html` | Your home page: name, one line about you, how to reach you |
| `now/index.html` | A [now page](https://nownownow.com/about): what you're doing this month |
| `unlisted-example/index.html` | An example unlisted page (household info), kept out of search engines |
| `404.html` | Shown for any page that doesn't exist |
| `style.css` | Shared styles with automatic dark mode. Change the four colours at the top |
| `robots.txt`, `humans.txt` | Standard small text files |
| `.well-known/security.txt` | Tells people how to report a security problem to you ([securitytxt.org](https://securitytxt.org)) |
| `.well-known/webfinger` | Lets people find your Mastodon account as `@you@yourdomain` |
| `.well-known/openpgpkey/` | Lets mail clients find your PGP key from your email address (WKD) |
| `.nojekyll` | Tells GitHub Pages to publish the `.well-known` folder, which it would otherwise skip |

Delete anything you don't want. The only file the site needs is `index.html` (plus `style.css`, unless you inline it).

## 1. Make your own copy

On GitHub, click **Use this template** → **Create a new repository**. Alternatively, fork the repository or clone it and push it to a new repository of your own.

> **The repository must be public** for GitHub Pages on a free account. GitHub Pro, Team and Enterprise can publish from a private repository, but the website is still public either way. Don't commit anything you wouldn't put on the open web.

## 2. Customise it

Search for these placeholders and replace them:

- `Your Name`, `you@example.com`, `example.com`
- `mastodon.social/@you`, `github.com/you`
- The text on the home page and the now page
- "Last updated" dates

To try it on your computer before publishing, run this from the repository folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## 3. Turn on GitHub Pages

1. In your repository, go to **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the **main** branch and the **/ (root)** folder, then **Save**.
4. After a minute or so, the site is live at `https://<your-username>.github.io/<repository-name>/`.

The pages link to `/style.css` from the root of the domain. On the temporary `github.io/<repository-name>/` address, styles won't load, so the site looks unstyled until you add your custom domain in the next step. If you'd rather not use a custom domain, name the repository `<your-username>.github.io` and the site is served from the root.

## 4. Use your own domain

This step puts the site at `https://example.com` while your email keeps working exactly as it does now.

### 4a. Verify the domain with GitHub (recommended)

Verifying the domain stops anyone else from claiming it for their own GitHub Pages site.

1. Go to your **account** settings (not the repository's): profile picture → **Settings** → **Pages** → **Add a domain**.
2. Enter `example.com`. GitHub shows a TXT record with a name like `_github-pages-challenge-<your-username>`.
3. Add that TXT record at your DNS provider, wait a few minutes, then click **Verify**.

### 4b. Add DNS records

At your DNS provider (often the same place you bought the domain), add these records:

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `<your-username>.github.io` |

`@` means the bare domain. Some providers want it left blank or written out as `example.com`.

**Don't touch your email records.** Leave your `MX` records, and the `TXT` records for SPF, DKIM and DMARC, exactly as they are. Website and email records live side by side without interfering with each other. If there's already an `A` or `AAAA` record on `@` (for example, a parking page from your registrar or email provider), remove it so only GitHub's records remain.

### 4c. Tell GitHub about the domain

1. Back in the **repository**, go to **Settings** → **Pages** → **Custom domain**.
2. Enter `example.com` and **Save**. GitHub commits a `CNAME` file to the repository. Pull it before your next push.
3. Wait for the DNS check to pass. This can take anywhere from minutes to a few hours.
4. Tick **Enforce HTTPS** once it becomes available. GitHub issues the certificate for you.

Your site is now at `https://example.com`, and `www.example.com` redirects to it.

## 5. Optional extras

### Publish your PGP key (WKD)

With Web Key Directory, mail clients such as Thunderbird, Mailvelope and GnuPG find your public key from your email address alone.

1. Find the WKD file name for your address:

   ```bash
   gpg --with-wkd-hash --fingerprint you@example.com
   ```

   Look for a line like `kei1q4tipxxu1yj79k9kfukdhfy631xe@example.com`. The part before the `@` is the file name.

2. Export your public key (binary, not armoured) under that name:

   ```bash
   gpg --no-armor --export you@example.com > .well-known/openpgpkey/hu/kei1q4tipxxu1yj79k9kfukdhfy631xe
   ```

3. Also export a readable copy for the "PGP key" link on the home page:

   ```bash
   gpg --armor --export you@example.com > key.asc
   ```

4. Commit, push, wait for Pages to publish, then test it:

   ```bash
   gpg --locate-keys --auto-key-locate clear,nodefault,wkd you@example.com
   ```

The empty `.well-known/openpgpkey/policy` file has to stay: clients check for it. Clients first look for an `openpgpkey.example.com` subdomain. If that doesn't exist, they fall back to these files, so don't create that subdomain.

If you don't use PGP, delete the `.well-known/openpgpkey` folder and the "PGP key" line in `index.html`.

### Mastodon on your own domain (WebFinger)

Edit `.well-known/webfinger` with your real server and username. People can then search for `@you@example.com` and find your account. Your account still lives on your Mastodon server; this file only points to it.

Also keep the `rel="me"` link in `index.html`. Then add `https://example.com` to the profile fields on Mastodon to get the green verified tick.

Limitations of a static file:

- **One account per domain.** The same file answers for every address at your domain.
- **Content type.** GitHub Pages serves the file without a JSON content type, and some servers may refuse it. Test by searching for `@you@example.com` from a different Mastodon server. If it doesn't resolve, delete the file; the `rel="me"` verification still works without it.

### security.txt

Update the `Expires` date before it passes, at least once a year. Also change the `Canonical` address to your domain.

## Unlisted pages: what they are and aren't

`unlisted-example/` shows how to keep a page out of search engines. It has a `noindex` tag, it isn't linked from anywhere, and `robots.txt` excludes it.

**That makes it unlisted, not private.** Anyone with the link can open it. If your repository is public, the page's contents are also visible on GitHub. GitHub Pages has no password protection.

To use it:

1. Rename the folder to something hard to guess, such as `house-7f3k9q2m`.
2. Don't add your real folder name to `robots.txt`. That file is public, so listing the folder would reveal its address.
3. Keep it to information you'd be fine with a stranger seeing: bin days, a plumber's number, where the stopcock is. **Never** include passwords, Wi-Fi keys, door codes, account numbers or ID numbers.

For pages that need to be really private, host them somewhere with a login in front. Cloudflare Pages with Cloudflare Access, for example, adds a free email-code sign-in.

## Things GitHub Pages can't do

A few email-domain extras need a **subdomain** with its own site, or custom HTTP headers. Neither fits in this repository:

- **MTA-STS** (`mta-sts.example.com/.well-known/mta-sts.txt`) asks other mail servers to deliver to you only over TLS.
- **Mail client autoconfig** (`autoconfig.example.com/mail/config-v1.1.xml`) sets up an account from just the email address.

Each of these can be its own tiny GitHub Pages repository with a custom domain of `mta-sts.example.com` or `autoconfig.example.com`.
