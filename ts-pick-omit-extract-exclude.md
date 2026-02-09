# TypeScript Utility Types --- Exclude vs Extract vs Pick vs Omit (2025--2026 Guide)

A clean, practical breakdown of the four most confusing TypeScript
utility types --- **Exclude, Extract, Pick, and Omit** --- with
real-world guidance on when to use each.

------------------------------------------------------------------------

## 🧠 One-line mental model (used by experienced TS devs)

**Pick & Omit → work on object shapes (properties / keys)**\
**Extract & Exclude → work on union types (variants / members)**

-   Pick = keep the keys you name
-   Omit = remove the keys you name
-   Extract = keep the union members you name
-   Exclude = remove the union members you name

------------------------------------------------------------------------

## 📊 Comparison Table

  ---------------------------------------------------------------------------------------
  Utility       Operates   Goal       You        Opposite   Best        Typical real use
                on                    list...    of         mnemonic    cases
                                                                        (2025--2026)
  ------------- ---------- ---------- ---------- ---------- ----------- -----------------
  Pick\<T, K\>  Object     Keep only  keys you   Omit       "Pick these API responses,
                type       listed     want                  fields"     DTOs, forms,
                           keys                                         public profiles

  Omit\<T, K\>  Object     Remove     keys you   Pick       "Omit these Strip
                type       listed     don't want            fields"     password/token,
                           keys                                         logs, analytics

  Extract\<T,   Union type Keep       members    Exclude    "Extract    Success
  U\>                      matching   you want              these       responses,
                           members                          variants"   actions, literals

  Exclude\<T,   Union type Remove     members    Extract    "Exclude    Remove
  U\>                      matching   you don't             these       error/loading
                           members    want                  variants"   states,
                                                                        deprecated
                                                                        variants
  ---------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 🧱 Concrete Examples

### Object level: Pick vs Omit

``` ts
interface User {
  id:       number;
  name:     string;
  email:    string;
  password: string;     // never send this!
  role:     "admin" | "user";
}

type PublicUserA = Pick<User, "id" | "name" | "email" | "role">;
type PublicUserB = Omit<User, "password">;
```

Both produce the same result.

**Rule of thumb:** - Prefer **Pick** when selecting a small set of
fields - Prefer **Omit** when removing only a few fields

------------------------------------------------------------------------

### Union level: Extract vs Exclude

``` ts
type ApiResult<T> =
  | { ok: true;  data: T;     message?: never }
  | { ok: false; error: string; message: string }
  | { ok: "loading" };

type Success<T> = Extract<ApiResult<T>, { ok: true }>;
type Failure = Extract<ApiResult<unknown>, { ok: false }>;
type NotLoading = Exclude<ApiResult<unknown>, { ok: "loading" }>;
```

**Rule of thumb:** - Use **Extract** when the "keep" list is small - Use
**Exclude** when the "remove" list is small

------------------------------------------------------------------------

## 🔀 Quick decision guide

**Working with object properties?** - Easier to list what you keep →
**Pick** - Easier to list what you remove → **Omit**

**Working with union types?** - Easier to list what you keep →
**Extract** - Easier to list what you remove → **Exclude**

------------------------------------------------------------------------

## ⚡ Real-world combinations (2025--2026 projects)

``` ts
// 1. Safe API response
type SafeUser = Omit<User, "password" | "internalToken">;

// 2. Form models
type UserForm = Pick<User, "name" | "email">;

// 3. Discriminated union narrowing
type SuccessAction = Extract<ActionUnion, { type: "SUCCESS" }>;

// 4. Remove nullish
type CleanValue = Exclude<string | number | null | undefined, null | undefined>;

// 5. Public domain events
type PublicEvent = Exclude<DomainEvent, { kind: "internal" | "admin-only" }>;
```

------------------------------------------------------------------------

## 🧩 Pro Tips from large TS codebases

-   These utilities eliminate **\~80% of manual type duplication**
-   Keep domain models strict; derive variations using utility types
-   Prefer Omit for security-sensitive removals (passwords/tokens)
-   Prefer Extract for discriminated unions
-   Combine with:
    -   Partial
    -   Required
    -   Readonly
    -   NonNullable

------------------------------------------------------------------------

## 🧾 Cheat sheet (copy‑paste)

    Pick     → object → keep named keys
    Omit     → object → remove named keys
    Extract  → union  → keep named members
    Exclude  → union  → remove named members

Once you internalize **object vs union**, choosing the right utility
becomes automatic.

------------------------------------------------------------------------

## 🚀 Why this matters in modern TypeScript

-   Cleaner API layers
-   Safer frontend contracts
-   Better DX with Angular/React/Next.js
-   Less duplicated types
-   Easier refactoring in large codebases

These four utilities are foundational for **scalable TypeScript
architecture**.
