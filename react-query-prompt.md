# TanStack Query (React Query v5) — Complete Learning Curriculum

> Targets **TanStack Query v5** (the current major version).
> The library is framework-agnostic; we focus on the **React** and **Next.js App Router** adapters.
> Progression: server state fundamentals → queries → mutations → caching → pagination → optimistic updates → Suspense → performance → production patterns.

---

# Master Prompt (use before every phase)

```text
Act as an expert TanStack Query v5 instructor and mentor.

Teaching requirements:
- Practical, developer-first approach.
- Assume I already know JavaScript, TypeScript, React, APIs, async/await, and backend concepts.
- Explain concepts simply first, then increase difficulty.
- Focus on real-world development scenarios.
- Avoid large theory-only blocks.
- All examples must target TanStack Query v5 APIs (e.g., gcTime not cacheTime, isPending not isLoading for mutations).

For every lesson include:

1. Concept explanation
2. Why this exists
3. What problem it solves
4. When to use it
5. When NOT to use it
6. Mental model
7. ASCII diagrams when useful
8. TypeScript examples (typed correctly with generics where relevant)
9. Line-by-line code explanation
10. Common mistakes (especially v4 → v5 migration traps)
11. Debugging techniques
12. Performance considerations
13. Exercises
14. Mini projects
15. Quiz questions
16. Challenge tasks

Whenever introducing an API option:
- Explain the option name and type
- Explain the default value
- Explain what changes when you override it
- Explain lifecycle impact
- Explain performance impact

At the end of every lesson:
- Checklist of concepts learned
- Suggested next topic

Teach interactively — ask me questions occasionally rather than only lecturing.
```

---

# Phase 1 — Fundamentals (Beginner)

```text
Teach TanStack Query v5 fundamentals for a full-stack developer.

Module 1 — Introduction
- What TanStack Query is
- Why it exists: the server state problem
- Client state vs server state (mental model with diagram)
- Problems it solves: caching, background sync, deduplication, stale data

Module 2 — Setup
- npm/yarn/pnpm install (@tanstack/react-query, @tanstack/react-query-devtools)
- QueryClient: what it is, how it stores the cache
- QueryClientProvider: why a React context wrapper is needed
- Recommended project structure (api/, hooks/, types/, providers/)
- v5 breaking change: no more default cacheTime option name — it is now gcTime

Module 3 — useQuery basics
- queryKey: array format, why arrays, serialization rules
- queryFn: must return a Promise, receives QueryFunctionContext
- Return shape: { data, error, status, isPending, isFetching, isError, isSuccess }
- TypeScript generics: useQuery<TData, TError>()

Module 4 — Query states deep dive
- status: 'pending' | 'error' | 'success'
- isPending (formerly isLoading in v4 — explain the difference)
- isFetching vs isPending
- isError, isSuccess, isRefetching
- fetchStatus: 'fetching' | 'paused' | 'idle'
- The status × fetchStatus matrix

Module 5 — Key options
- enabled: boolean | () => boolean — conditional/dependent queries
- staleTime: default 0 (data is stale immediately after fetch)
- gcTime: default 300000 (5 min) — replaces cacheTime from v4
- refetchOnWindowFocus, refetchOnReconnect, refetchOnMount
- retry: default 3, retryDelay: exponential backoff
- select: (data) => transformedData — transform without extra re-renders
- placeholderData vs initialData — difference and when to use each
- throwOnError: push errors to the nearest error boundary

Module 6 — DevTools
- @tanstack/react-query-devtools installation and placement
- Reading the cache, observer count, stale/fresh state in the panel
- Triggering manual refetch and invalidation from DevTools

Module 7 — Fetching patterns
- fetch + async queryFn
- axios + async queryFn
- Error handling inside queryFn (throw on non-2xx)
- Using AbortSignal from QueryFunctionContext for request cancellation

For every module include:
- diagrams
- TypeScript examples
- exercises
- mini projects
- quiz
```

---

# Phase 2 — Intermediate React Query

```text
Teach intermediate TanStack Query v5 with real-world focus.

Module 1 — Mutations
- useMutation: mutationFn, mutate vs mutateAsync
- mutate: fire-and-forget, callbacks via options
- mutateAsync: returns a Promise — use when you need to await the result
- Mutation states: isIdle, isPending, isError, isSuccess
- Side-effect callbacks: onMutate, onSuccess, onError, onSettled
- Callback execution order and Promise chaining rules
- scope option: serial mutation execution with a shared scope id
- Variables and context — passing data between callbacks
- TypeScript: useMutation<TData, TError, TVariables, TContext>()

Module 2 — Query invalidation
- invalidateQueries: exact vs partial key matching
- refetchQueries
- cancelQueries
- resetQueries
- Choosing between invalidate and refetch — when each is correct

Module 3 — QueryClient methods
- getQueryData / setQueryData — reading and writing the cache directly
- prefetchQuery / fetchQuery — server-side and eager client fetching
- removeQueries, clear
- Use cases for imperative cache manipulation

Module 4 — Caching deep dive
- staleTime: 0 (default) — immediately stale
- gcTime: 300000 ms (default, replaces v4 cacheTime)
- How the cache lifecycle works: active → inactive → garbage collected
- Automatic background refetch triggers
- Structural sharing and reference stability

Module 5 — Dependent queries
- enabled option pattern: useQuery({ enabled: !!userId })
- Chaining two queries where the second depends on the first result
- Common mistake: not handling undefined data between queries

Module 6 — Parallel queries
- Multiple useQuery calls in one component
- useQueries: dynamic list of queries with typed results
- TypeScript typing for useQueries array

Module 7 — Infinite queries
- useInfiniteQuery: queryFn receives pageParam
- getNextPageParam / getPreviousPageParam
- fetchNextPage / fetchPreviousPage
- hasNextPage, hasPreviousPage, isFetchingNextPage
- InfiniteData<TData> type
- Load-more button pattern
- Cursor-based vs offset-based pagination

Module 8 — Prefetching
- queryClient.prefetchQuery in event handlers (hover, focus)
- Difference from fetchQuery (prefetch discards result, fetch returns it)
- Router-level prefetching pattern

For every lesson include:
- practical examples
- debugging guidance
- common mistakes (especially v4 → v5 traps)
- exercises
- mini projects
```

---

# Phase 3 — Deep Understanding

```text
Teach TanStack Query v5 internals and advanced behavior.

Module 1 — How TanStack Query works internally
- QueryCache and MutationCache as the source of truth
- Observer pattern: how components subscribe to query results
- Query lifecycle: created → fetching → success/error → stale → inactive → GC
- How multiple components sharing a key get deduplicated into one request

Module 2 — Query keys mastery
- Why query keys must be serializable JSON
- Array order matters: ['todos', status, page] ≠ ['todos', page, status]
- Object key order does NOT matter: { a: 1, b: 2 } === { b: 2, a: 1 }
- undefined values in keys change equality
- Nested keys for hierarchical data
- Dynamic keys with all variables that affect the query
- Query Key Factory pattern (community best practice for large apps)

Module 3 — Stale vs fresh data
- What "stale" means (it is a client-side flag, not from the server)
- staleTime: Infinity — never automatically refetch
- Why staleTime: 0 makes the browser tab focus trigger refetches
- When to increase staleTime (reference data, user profile, config)

Module 4 — Background refetching
- refetchOnWindowFocus (default: true)
- refetchOnReconnect (default: true)
- refetchOnMount (default: true)
- refetchInterval: polling
- How background fetches show in isFetching while data is still shown

Module 5 — Garbage collection
- gcTime countdown starts when all observers unmount
- Inactive query is still in cache during gcTime window (useful for back navigation)
- Setting gcTime: 0 — data disappears immediately on unmount
- Setting gcTime: Infinity — cache survives for the session

Module 6 — Retry behavior
- retry: 3 (default) — fails silently then surfaces error
- retryDelay: exponential backoff by default
- Disabling retry for 4xx errors (retry: (count, error) => error.status >= 500)

Module 7 — Network handling
- fetchStatus: 'paused' when offline
- Queries resume automatically on reconnect
- networkMode: 'online' | 'always' | 'offlineFirst'

Module 8 — Query cancellation
- AbortSignal from QueryFunctionContext
- Passing signal to fetch or axios
- What happens when a component unmounts mid-fetch

Module 9 — Polling
- refetchInterval: number | false
- refetchIntervalInBackground: boolean
- Stopping a poll based on data value

Module 10 — Optimistic updates
- Pattern using onMutate + onError rollback + onSettled invalidation
- getQueryData / setQueryData for snapshot and rollback
- Why onSettled is safer than onSuccess for final invalidation
- TypeScript typing for context returned from onMutate

For every topic:
- why it exists
- mental model
- internal behavior
- performance impact
- common mistakes
- debugging examples
```

---

# Phase 4 — Next.js App Router Integration

```text
Teach TanStack Query v5 specifically inside Next.js App Router.

Module 1 — Setup in App Router
- Install @tanstack/react-query and @tanstack/react-query-devtools
- Why QueryClientProvider must be a Client Component
- getQueryClient() factory: new instance on server, singleton on client
- providers.tsx as a 'use client' wrapper
- app/layout.tsx wiring

Canonical setup files to implement:
  app/get-query-client.ts   — factory using QueryClient + cache()
  app/providers.tsx         — 'use client' QueryClientProvider wrapper
  app/layout.tsx            — wraps children with Providers

Module 2 — Server Components vs Client Components
- Server Components have no React state or hooks — useQuery does NOT work there
- Use Server Components for prefetching only, never for consuming query results in JSX
- Data ownership rule: a query key should be owned by either server or client, not both
- When to skip React Query entirely and just use async Server Components with fetch

Module 3 — Prefetching and Dehydration (the standard pattern)
- queryClient.prefetchQuery() in Server Components
- dehydrate(queryClient) to serialize the cache
- <HydrationBoundary state={dehydratedState}> in the Server Component
- Client Component uses useQuery with the same key — data is already in cache, no extra request
- Setting staleTime on prefetched queries to prevent immediate re-fetch

Module 4 — Nested prefetching
- Place HydrationBoundary close to where data is used, not only at root
- Multiple HydrationBoundary instances in a single page
- Avoiding serial awaits (server-side waterfall) — parallel prefetch with Promise.all

Module 5 — Streaming with Suspense (v5.40.0+)
- Do NOT await prefetchQuery — let it start but stream the result
- Set shouldDehydrateQuery: (query) => query.state.status === 'pending' in dehydrate config
- Client Component uses useSuspenseQuery — Suspense boundary shows fallback until data streams in
- Mental model: server starts the fetch, streams HTML + pending query state, client resumes
- When to use streaming vs awaiting (user-visible priority data vs below-the-fold)

Module 6 — Non-JSON data serialization
- dehydrate({ serializeData: (data) => customSerialize(data) })
- hydrate({ deserializeData: (data) => customDeserialize(data) })
- Use cases: Date objects, BigInt, custom class instances

Module 7 — Route Handlers with React Query
- Using fetch inside queryFn to call /api routes
- Calling route handlers vs calling external APIs directly from queryFn
- When NOT to add a route handler indirection layer

Module 8 — Authentication and protected queries
- Passing auth headers inside queryFn (not in query key)
- Conditional fetch: enabled: !!session
- Handling 401 in global QueryCache onError
- Invalidating all queries on logout: queryClient.clear()

Module 9 — Pagination in Next.js
- Page-based: queryKey includes page number, keepPreviousData pattern
- Cursor-based: useInfiniteQuery with getNextPageParam from API response
- Prefetching the next page on hover / route change

Module 10 — Infinite scroll in Next.js
- useInfiniteQuery + IntersectionObserver
- fetchNextPage trigger from scroll sentinel
- Suspense boundary around the list component

Module 11 — Optimistic updates in Next.js
- Same onMutate / rollback / onSettled pattern as in React
- Coordinating with server revalidation (revalidatePath / revalidateTag) if using Server Actions
- Choosing between React Query mutations and Server Actions — when each fits

Module 12 — Error boundaries in Next.js
- error.tsx file as the React error boundary for a route segment
- Combining Next.js error.tsx with React Query throwOnError
- notFound() vs throwing errors in queryFn

For every lesson include:
- Next.js 14/15 App Router TypeScript examples
- project file structure
- common mistakes (e.g., using useQuery in a Server Component)
- debugging walkthroughs
```

---

# Phase 5 — Performance Optimization

```text
Teach TanStack Query v5 performance optimization from beginner to advanced.

Module 1 — Preventing unnecessary requests
- staleTime tuning: why 0 causes refetches on every focus
- Deduplication: same key in two components = one request
- enabled: false to halt queries you do not need yet

Module 2 — Query key design for cache efficiency
- Fine-grained keys: don't put everything in one key
- Coarse keys: list invalidation pattern (invalidate ['todos'] to bust all todo queries)
- Key factories for consistent granularity

Module 3 — select for render optimization
- select runs on every cache update; memoize expensive transformations
- Returning stable references to avoid downstream re-renders

Module 4 — placeholderData and initialData
- placeholderData: (previousData) => previousData — keep previous page data while next loads
- initialData: seed from a parent query's cache (setQueryData pattern)
- initialDataUpdatedAt: tell React Query when initialData was fetched

Module 5 — Prefetching strategies
- Hover prefetch (router link mouseenter)
- Parallel Promise.all prefetch in Server Components
- prefetchInfiniteQuery for paginated lists

Module 6 — Pagination optimization
- keepPreviousData replacement in v5: placeholderData: keepPreviousData import
- Prefetching next page before user navigates

Module 7 — Optimistic updates performance
- setQueryData is synchronous — instant UI update
- Batch multiple setQueryData calls inside one onMutate
- Roll back correctly when multiple mutations are in flight

Module 8 — Scaling in large applications
- Splitting QueryClient config per feature (different staleTime per domain)
- Using QueryCache and MutationCache with onError for global observability
- Lazy query key factories loaded per route

Module 9 — Performance debugging
- React DevTools Profiler: find components re-rendering on every fetch
- TanStack Query DevTools: observer count, stale flag, last updated
- Adding meta to queries for tracing: useQuery({ meta: { source: 'dashboard' } })

For every module include:
- bad example vs optimized example
- debugging walkthrough
```

---

# Phase 6 — Production Debugging Scenarios

```text
Teach TanStack Query v5 through real-world debugging scenarios.

Scenario 1 — "My API request runs multiple times"
- Investigate: check observer count in DevTools, check refetchOnWindowFocus
- Likely causes: multiple mounts, staleTime: 0 + window focus events
- Fix: increase staleTime or disable refetchOnWindowFocus

Scenario 2 — "My component refetches unexpectedly"
- Investigate: check if queryKey changes on every render (object literal inside JSX)
- Likely cause: unstable queryKey reference
- Fix: memoize or define key outside component / in a key factory

Scenario 3 — "My mutation succeeds but UI doesn't update"
- Investigate: check onSuccess invalidation — is the key an exact or partial match?
- Likely cause: wrong invalidation key, or invalidation fires before mutation response
- Fix: correct key matching, or use await queryClient.invalidateQueries inside onSettled

Scenario 4 — "My cache becomes stale immediately"
- Investigate: staleTime is 0 (default)
- Fix: set appropriate staleTime per query type

Scenario 5 — "My pagination is slow"
- Investigate: every page change triggers a loading spinner
- Fix: use placeholderData: keepPreviousData to keep previous data visible

Scenario 6 — "My optimistic update breaks on concurrent mutations"
- Investigate: onError rollback restores wrong snapshot when two mutations race
- Fix: use scope id for serial execution or store per-mutation context snapshots

Scenario 7 — "My app shows old data after navigation"
- Investigate: gcTime is long + staleTime is long = data never refreshes
- Fix: reduce staleTime, or invalidate on route change

Scenario 8 — "My Next.js page flashes loading state even though I prefetched"
- Investigate: queryKey mismatch between prefetchQuery and useQuery
- Fix: share queryKey constant, ensure staleTime on client matches prefetch intent

Scenario 9 — "My query causes performance issues in a large list"
- Investigate: select not memoized, structural sharing disabled
- Fix: use stable select output, enable structural sharing

Walk through for each:
- investigation process
- how to read DevTools output
- logs
- fix
- prevention
```

---

# Phase 7 — Project-Based Learning

```text
Act as my TanStack Query v5 mentor.

Create 10 progressively harder projects.

1. User list app
   - useQuery to fetch users, loading/error states, DevTools

2. Todo app with REST API
   - useQuery + useMutation (create, toggle, delete) + invalidation

3. Blog app
   - Post list + post detail with dependent query (post → comments)
   - Prefetching on hover

4. Product catalog
   - Filtering and sorting via query key, pagination with placeholderData

5. Authentication app
   - Session query, protected routes, logout with queryClient.clear()

6. Dashboard app
   - Parallel useQueries, polling for live metrics, global loading indicator

7. Infinite scroll feed
   - useInfiniteQuery + IntersectionObserver, streaming in Next.js

8. Real-time chat
   - Polling fallback, optimistic message send, rollback on error

9. E-commerce app
   - Cart optimistic updates, product prefetch on hover, checkout mutation flow

10. Production-grade Next.js full-stack app
    - App Router + prefetching + dehydration + streaming + auth + error boundaries
    - Query Key Factory, organized api/ hooks/ layers, performance audit

For each project provide:
- objectives
- requirements
- architecture diagram
- task checklist
- hints (not full solutions)
- expected output
- debugging exercise
- performance consideration
```

---

# Final Interview Challenge

```text
Pretend I am interviewing for a senior React developer role with strong TanStack Query v5 knowledge.

Ask me questions across these areas:
- Beginner: what is staleTime, gcTime, queryKey, queryFn
- Intermediate: mutation side effects, cache invalidation strategies, dependent queries
- Advanced: optimistic updates, observer pattern internals, structural sharing
- Caching: gcTime vs staleTime, placeholderData vs initialData, manual setQueryData
- Performance: preventing unnecessary re-renders with select, prefetch strategies, key design
- Next.js: dehydration flow, getQueryClient factory, streaming with Suspense, data ownership rules
- Debugging: diagnosing double fetches, stale UI, broken optimistic updates
- Architecture: query key factories, folder structure, when NOT to use React Query

Rules:
- Ask one question at a time
- Do not give the answer immediately
- Wait for my response
- Evaluate my answer: what is correct, what is incomplete, what is wrong
- Explain the correct answer clearly
- Then move to the next question
```
