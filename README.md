# Next.js Scroll Restorer

![NPM Version](https://img.shields.io/npm/v/next-scroll-restorer)
![NPM Downloads](https://img.shields.io/npm/dm/next-scroll-restorer)
![NPM License](https://img.shields.io/npm/l/next-scroll-restorer)
![npm bundle size](https://img.shields.io/bundlephobia/min/next-scroll-restorer)
![NPM Type Definitions](https://img.shields.io/npm/types/next-scroll-restorer)

<img width="1536" height="1024" alt="rest" src="https://github.com/user-attachments/assets/3f650fc8-16ff-4d4d-92a7-f3048e56204a" />

[next-scroll-restorer](https://www.npmjs.com/package/next-scroll-restorer) restores scroll positions when you navigate back or forward in a Next.js App Router application.

## Requirements

- Next.js 15 or 16 with the App Router and React 19.
- Keep Next.js and React up to date in your application. They are peer dependencies.
- Leave the experimental Next.js `scrollRestoration` option disabled.

## Install

```sh
npm install next-scroll-restorer
# or
pnpm add next-scroll-restorer
# or
yarn add next-scroll-restorer
```

## Usage

Mount the restorer once in a layout shared by the routes where you want to restore scroll positions. Use the root layout to cover the whole app.

Create `app/ClientSideScrollRestorer.tsx`.

```tsx
'use client';

import { useScrollRestorer } from 'next-scroll-restorer';

export default function ClientSideScrollRestorer() {
	useScrollRestorer();
	return null;
}
```

Wrap the component in [Suspense](https://nextjs.org/docs/messages/missing-suspense-with-csr-bailout) in `app/layout.tsx` so that the rest of the page can render statically.

```tsx
import { type ReactNode, Suspense } from 'react';
import ClientSideScrollRestorer from './ClientSideScrollRestorer';

export default function RootLayout({ children }: { children: ReactNode }) {
	return (
		<html lang="en">
			<body>
				<Suspense fallback={null}>
					<ClientSideScrollRestorer />
				</Suspense>
				{children}
			</body>
		</html>
	);
}
```

Scroll down a long page, follow a link, then use the browser's Back button. The previous page should return to the position where you left it.

---

Made by [Revotale](https://revotale.com) ❤️.
