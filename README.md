# Rahbar — Legal Website

Static legal pages for the **Rahbar (رہبر)** Android app — a men's stamina & health
guidance companion. Built to be deployed on Vercel and linked from the Google Play Store listing.

## Pages

| Page | Path | Play Store use |
| --- | --- | --- |
| Home | `/` | Landing / index |
| Privacy Policy | `/privacy-polices` | Data safety → Privacy policy URL |
| Terms & Conditions | `/terms-and-condition` | — |
| Account Deletion | `/account-deletion` | Data deletion request URL |

Friendly redirects are configured in `vercel.json` (e.g. `/privacy`, `/terms`,
`/delete-account`), and `cleanUrls` serves pages without the `.html` extension.

## Deploy to Vercel

**Option A — Dashboard (easiest)**
1. Go to [vercel.com/new](https://vercel.com/new) and import the
   `muqtasid-rana/clientAPKweb` GitHub repo.
2. Framework preset: **Other**. No build command, no output directory — it's static.
3. Click **Deploy**. You'll get a URL like `https://client-apk-web.vercel.app`.

**Option B — CLI**
```bash
npm i -g vercel
vercel        # preview
vercel --prod # production
```

## Play Store links

Once deployed, use these in the Play Console:
- Privacy policy: `https://<your-domain>/privacy-polices`
- Account deletion: `https://<your-domain>/account-deletion`

## Contact

abdullaheservices@gmail.com
