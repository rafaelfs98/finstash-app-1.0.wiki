
This document outlines the steps to configure Supabase in the FINSTASH project. The setup involves creating dedicated services for Supabase, along with the implementation of custom hooks to facilitate the usage of specific functionalities, such as data fetching.

## Folder Structure Created

```plaintext
src
│
├── services
│   ├── supabase
│   │   └── supabaseClient.ts
│   └── Types
│       └── supabase.ts
└── hooks
    └── useFetcher.ts
```

## Description of Folders and Files

### 1. `supabaseClient.ts`

- **Path:** `src/services/supabase/supabaseClient.ts`
- **Description:**
  - This file contains the configuration and instance of the Supabase client. It uses environment variables for authentication and provides a preconfigured instance ready to be used in other parts of the application.

### 2. `supabase.ts`

- **Path:** `src/services/Types/supabase.ts`
- **Description:**
  - This file contains TypeScript types related to Supabase, such as types for data returned from queries.


### 3. `useFetcher.ts`

- **Path:** `src/hooks/useFetcher.ts`
- **Description:**
  - This custom hook, `useFetcher`, utilizes SWR to simplify data fetching from Supabase. It encapsulates the logic for fetching, state management, and automatic revalidation.

## Usage

To use Supabase in your FINSTASH project, import the client and necessary hooks into the components or services where they will be used. Ensure that you have correctly configured environment variables for authentication.

**Example Usage:**
```typescript
import useFetcher from '../hooks/useFetcher';

const { data, error, isLoading, mutate } = useFetcher<Type>('your-supabase-route');
```

This structure provides a clear organization for services related to Supabase and custom hooks in your FINSTASH project. Customize as needed based on the specific requirements of your application.
