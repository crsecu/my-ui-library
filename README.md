# React UI Component Library

A small library of reusable React + TypeScript components, documented in Storybook with their variants and interactive states.

**[Live Storybook](https://crsecu-ui-library.vercel.app)**

![Storybook screenshot](./docs/storybook.png)

## Components

| Component | What it does |
| --- | --- |
| `AsyncContent` | A UI boundary for async requests: shows a loader, an error state, or the results based on the request `status`. Supports custom error and results components. |
| `Button` | Reusable button with variants and an optional loading state |
| `Loader` | Mini loader, sized to fit inside buttons |
| `Input` | Text input with label; error messages appear in a tooltip |
| `Select` | Dropdown select with built-in search |
| `Modal` | Dialog that opens over the page, with support for nested modals |
| `Tooltip` | Small hint shown on hover or focus |
| `ErrorDisplay` | Consistent way to show error messages |

## Featured: AsyncContent

Most screens that fetch data repeat the same logic: show a loader, handle errors, then render the results. `AsyncContent` puts that logic in one place.

```tsx
const { status, data, error } = useApiRequest(fetchUsers);

<AsyncContent status={status} data={data} error={error}>
  {({ data }) => <UserList users={data} />}
</AsyncContent>
```

| Request status | What renders |
| --- | --- |
| Initial / loading | Loader |
| Error | Default error UI, or a custom `errorComponent` (receives `error`) |
| Completed | `children`, or a custom `resultsComponent` (receives `status` and `data`) |

It isn't tied to any API endpoint, so it works with any request that returns a `status`.

## Tech stack

- React, TypeScript
- Storybook for documentation and visual testing
- Vitest + React Testing Library for unit tests

## Testing

Every component has unit tests that check it renders the right UI for each state. For `AsyncContent`, tests confirm:

- The correct UI renders for each request state
- `status` and `data` are passed to the results content
- `error` is passed to a custom error component

## Run it locally

```bash
git clone https://github.com/crsecu/my-ui-library.git
cd my-ui-library
npm install
npm run storybook
```

Run the tests (some run in a headless browser, so install Playwright's Chromium once first):

```bash
npx playwright install chromium
npm test
```