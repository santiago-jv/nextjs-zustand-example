# Next.js login with Zustand

Example login flow using the Next.js App Router and a Zustand authentication store. Start at `src/app/auth/login/`, follow form submission through `src/components/auth/FormContainer/`, then inspect `src/store/auth/`.

## Local development

Review `src/global.constants.ts` and `src/api/http-api.ts` for the API endpoint. Login needs a compatible backend. Use a test account.

```sh
npm ci
npm run dev
```

Run `npm run build` to check the production build locally.
