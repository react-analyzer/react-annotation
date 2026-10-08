# react-annotation

The [Flow's React Syntax](https://flow.org/en/docs/react) in TypeScript with an intuitive JSDoc-compliant annotation.

> [!WARNING]
> This project is still in the very early stages of development and is not yet ready for use.

## Annotation Syntax

Annotations are ordinary JSDoc comment blocks, parsed with the same grammar that `tsc` uses for JSDoc. Three tags are defined:

- `@component` — a flag tag (like `@deprecated`) that marks a function declaration as a React component, analogous to Flow's `component` keyword.
- `@hook` — a flag tag that marks a function declaration as a React hook, analogous to Flow's `hook` keyword. When attached to a value rather than a declaration, it carries a function type expression: `@hook {(x: boolean) => boolean}`.
- `@renders {Type}` — a typed tag whose payload is a JSDoc type expression in braces, analogous to Flow's `renders` keyword. Braces are required: without them `tsc` parses the payload as a parameter name, not a type.

The render type variants map to JSDoc type operators that `tsc` already parses:

| Flow syntax  | JSDoc annotation  | Meaning                            |
| ------------ | ----------------- | ---------------------------------- |
| `renders T`  | `@renders {T}`    | renders exactly one `T` element    |
| `renders? T` | `@renders {?T}`   | renders a `T` element or nothing   |
| `renders* T` | `@renders {...T}` | renders any number of `T` elements |

`{?T}` is the JSDoc nullable type and `{...T}` is the JSDoc variadic type; both are part of the JSDoc type-expression grammar supported by `tsc`.

Free-form text above the first tag is the documentation of the annotated symbol, following the standard JSDoc convention.

## Component Annotation

### Basic Usage

You can declare a component with Component Annotation by adding a comment block above the component declaration. The comment block must contain the `@component` tag; any text above the tags documents the component.

```tsx
import * as React from "react";

/**
 * Greets a person by name and age.
 *
 * @component
 */
function Introduction({ name, age }: { name: string; age: number }) {
  return <h1>My name is {name} and I am {age} years old</h1>;
}
```

Component props stay ordinary TypeScript types. As in Flow's component syntax, props are read-only inside the component body: `@react-annotation/typescript-plugin` reports an error if a component mutates its props.

### Rules for Components

Component Annotation enforces a few restrictions in components to help ensure correctness:

1. The return values must be a subtype of `React.ReactNode`, otherwise React may crash while rendering your component.
2. All branches of a component must end in an explicit return. Even though `undefined` is a valid return value, we've seen many instances where an explicit return would have prevented bugs in production.
3. You cannot use `this` in a component.
4. You cannot define a component inside another component or a hook. A nested component gets a new identity on every render, causing React to unmount and remount it each time. Use a regular function instead if the inner "component" doesn't use hooks, or move the component to the top level.
5. Components cannot be called as plain functions — they can only be rendered as JSX. Use `<Greeting />` instead of `Greeting(props)`.

So these components are invalid:

```tsx
import * as React from "react";

/**
 * @component
 */
function InvalidReturnValue() {
  return new Object(); // ERROR: Value does not match `React.ReactNode` type [incompatible-type]
}

/**
 * @component
 */
function ImplicitReturn({ someCond }: { someCond: boolean }) {
  // ERROR: component ImplicitReturn is not guaranteed to reach a return statement [component-missing-return]
  if (someCond) {
    return <h1>Hello World!</h1>;
  }
  // ERROR: No return in this branch
}

/**
 * @component
 */
function UsesThis() {
  this.foo = 3; // ERROR: Accessing `this` [component-this-reference]
  return null;
}

/**
 * @component
 */
function Outer() {
  /**
   * @component
   */
  function Nested() {
    // ERROR: Cannot define a component inside another component [nested-component]
    return <h1>Nested</h1>;
  }
  return <Nested />;
}

/**
 * @component
 */
function Greeting() {
  return <h1>Hello</h1>;
}
const elem = Greeting({}); // ERROR: React components cannot be called, use <Greeting /> instead [react-rule-call-component]
```

## Hook Annotation

### Basic Usage

```tsx
import { useEffect, useState } from "react";

/**
 * @hook
 */
export function useOnlineStatus(initial: boolean): boolean {
  const [isOnline, setIsOnline] = useState(initial);
  useEffect(() => {
    // ...
  }, []);
  return isOnline;
}
```

### Hook Type Annotations

Because hook types and function types aren't compatible (see below), a value can be annotated as having a hook type by giving `@hook` a function type expression — the JSDoc counterpart of Flow's `hook (boolean) => boolean` type annotation:

```tsx
declare function experiment(name: string): boolean;

/** @hook */
declare function useOnlineStatus(x: boolean): boolean;

/** @hook */
declare function useAlwaysOnlineStatus(x: boolean): boolean;

/** @hook {(x: boolean) => boolean} */
export const useGKOnlineStatus = experiment("show_online_status")
  ? useOnlineStatus
  : useAlwaysOnlineStatus;
```

### Enforcing the Rules of React with Hook Syntax

With hook annotation, we can now unambiguously distinguish syntactically between hooks and non-hooks. `@react-annotation/typescript-plugin` will use this information to enforce a number of the [rules of hooks](https://react.dev/reference/rules) and Rules of React generally.

### Preventing Unsafe Mutation

According to the Rules of React, refs aren't allowed to be read from or written to while a component is rendering, and the return value of other hooks (especially `useState`) cannot be safely mutated directly at all. By making hooks a first-class concept, these issues can be detected early, rather than depending on testing to uncover them:

```tsx
import { useEffect, useRef, useState } from "react";

/**
 * @component
 */
function MyComponent() {
  const ref = useRef<number>(null);
  const [state, setState] = useState<{ val: number }>({ val: 0 });

  state.val = 42; // ERROR: cannot mutate return value of hook [react-rule-hook-mutation]

  return (
    <div>
      {ref.current /* ERROR: cannot read ref during rendering [react-rule-unsafe-ref] */}
    </div>
  );
}
```

Hook arguments are read-only for the same reason component props are:

```tsx
/**
 * @hook
 */
function useIllegalMutation(values: number[]) {
  values[0] = 42; // ERROR: mutating argument to hook [react-rule-unsafe-mutation]
  // ...
}
```

### Preventing Conditional Hook Calls

The Rules of Hooks prohibit hooks from being called conditionally:

```tsx
/**
 * @hook
 */
function useOnlineStatus(): boolean {
  return true;
}

/**
 * @component
 */
function StatusBar({ shouldShowOnlineStatus }: { shouldShowOnlineStatus: boolean }) {
  if (shouldShowOnlineStatus) {
    const onlineStatus = useOnlineStatus(); // ERROR: React hooks cannot be called in conditional contexts [react-rule-hook-conditional]
  }

  return null;
}
```

### Preventing Conflation of Hooks and Functions

The distinction between hooks and regular functions is reflected in the JSDoc annotations. Because of the different properties that hooks and functions must obey, it’s a TypeScript error to pass a value defined as a hook into a position that expects a function type, and an error to pass a regular JavaScript function into a position that expects a hook.

```tsx
import { useEffect, useState } from "react";

/** @hook */
function useMultiplier(x: number): number {
  const [y, setY] = useState(1);
  useEffect(() => {
    setY(0);
  });
  return x * y;
}

/** @component */
function Mapper({ args }: { args: number[] }) {
  const multArgs = args.map(useMultiplier);
  //                        ^^^^^^^^^^^^^
  //                        - ERROR: Expected a function type instead of a React hook [react-rule-hook-incompatible]

  return multArgs;
}
```

In addition, Hook Annotation enforces that callees with hook-like names inside hooks and components are indeed hooks, and that hook callees conform to the naming convention (a name beginning with `use` followed by a capitalized letter). We also ensure that callees inside of regular function definitions are never hooks.

```tsx
/** @hook */
function useHook() {
  return null;
}

function regularJavascript() {
  const x = useHook();
  //        ^^^^^^^^^
  //       - ERROR: Cannot call a hook outside of a component or hook [react-rule-hook-definitely-not-in-component-or-hook]
}

/** @component */
function Component() {
  const renamedHook = useHook;
  renamedHook();
  // ^ ERROR: Cannot call a hook whose name does not begin with `use` [react-rule-hook-naming-convention]

  return null;
}
```

## Render Types

A component can declare what it renders using the `@renders` tag:

```tsx
import * as React from "react";

/**
 * @component
 */
function Header({ size, color }: { size: string; color: string }) {
  return <div />;
}

/**
 * @component
 * @renders {Header}
 */
function LargeHeader({ color }: { color: string }) {
  return <Header size="large" color={color} />; // Ok!
}
```

When you declare that your component renders some specific element, you can return any component that eventually renders that component in its renders chain:

```tsx
import * as React from "react";

/**
 * @component
 */
function Header({ size, color }: { size: string; color: string }) {
  return <div />;
}

/**
 * @component
 * @renders {Header}
 */
function LargeHeader({ color }: { color: string }) {
  return <Header size="large" color={color} />;
}

/**
 * @component
 * @renders {Header}
 */
function LargeBlueHeader() {
  // You could also use `@renders {LargeHeader}` above
  return <LargeHeader color="blue" />;
}
```

Components can specify props that render specific elements:

```tsx
import * as React from "react";

/**
 * @component
 */
function Header({ size, color, message }: { size: string; color: string; message: string }) {
  return <h1 style={{ color }}>{message}</h1>;
}

interface LayoutProps {
  /**
   * @renders {Header}
   */
  header: React.ReactElement;
}

/**
 * @component
 */
function Layout({ header }: LayoutProps) {
  return (
    <div>
      {header}
      <section>Hi</section>
    </div>
  );
}
```

And you can pass an element of either Header, or an element of a component that renders `Header`, to that prop:

```tsx
<Layout header={<LargeBlueHeader />} />;
```

You cannot pass a component that does not render a header to a render type expecting a header:

```tsx
import * as React from "react";

/**
 * @component
 */
function Footer() {
  return <footer />;
}

interface HeaderProps {
  size: string;
  color: string;
  message: string;
}

/**
 * @component
 * @renders {Header}
 */
function Header({ size, color, message }: HeaderProps) {
  return <h1 style={{ color }}>{message}</h1>;
}

interface LayoutProps {
  /**
   * @renders {Header}
   */
  header: React.ReactElement;
}

/**
 * @component
 */
function Layout({ header }: LayoutProps) {
  return <div>{header}</div>;
}

<Layout header={<Footer />} />;
//              ^^^^^^^^^^
//             - ERROR: `Footer` element does not render `Header` in property `header`. [incompatible-type]
```

### Integrating with a design system

Render types are designed to make integrating with a design system simple. If a prop in the design system component expects a render type, you can copy/paste that type onto your component to integrate with the design system:

```tsx
import * as React from "react";

/**
 * @component
 */
function Header() {
  return <h1>Header!</h1>;
}

interface LayoutProps {
  /**
   * @renders {Header}
   */
  header: React.ReactElement;
}

/**
 * @component
 * @renders {Header}
 */
function Layout({ header }: LayoutProps) {
  return <div>{header}</div>;
}

// Copy-paste the header props' type!
/**
 * @component
 * @renders {Header}
 */
function ProductHeader() {
  // We must return a value that renders a Header to satisfy the signature
  return <Header />;
}

// And now you can integrate with the design system!
<Layout header={<ProductHeader />} />; // OK!
```

### Rendering Optional Elements

You may want to describe a component that can take a child that may eventually render an element or nothing. You can use the nullable variant `@renders {?T}` — the JSDoc counterpart of Flow's `renders?` — to achieve this:

```tsx
import * as React from "react";

/**
 * @component
 */
function DesignSystemCardFooter() {
  return <div>Footer Content</div>;
}

interface DesignSystemCardProps {
  children: React.ReactNode;
  /**
   * @renders {?DesignSystemCardFooter}
   */
  footer?: React.ReactElement;
}

/**
 * @component
 */
function DesignSystemCard({ children, footer }: DesignSystemCardProps) {
  return <div>{children}{footer}</div>;
}

// With these definitions, all of the following work:

<DesignSystemCard footer={<DesignSystemCardFooter />}>Card</DesignSystemCard>;
<DesignSystemCard footer={null}>Card</DesignSystemCard>;
<DesignSystemCard footer={undefined}>Card</DesignSystemCard>;
<DesignSystemCard footer={false}>Card</DesignSystemCard>;

/**
 * @component
 * @renders {?DesignSystemCardFooter}
 */
function ProductFooter({ hasFooter }: { hasFooter?: boolean }) {
  return hasFooter && <DesignSystemCardFooter />;
}

<DesignSystemCard footer={<ProductFooter />}>Card</DesignSystemCard>;
```

### Rendering Lists

You may want to describe a component that can take any amount of children that render a specific element as props. You can use the variadic variant `@renders {...T}` — the JSDoc counterpart of Flow's `renders*` — to achieve this:

```tsx
import * as React from "react";

/**
 * @component
 */
function DesignSystemMenuItem() {
  return <li>Menu Item</li>;
}

interface DesignSystemMenuProps {
  /**
   * @renders {...DesignSystemMenuItem}
   */
  children: React.ReactNode;
}

/**
 * @component
 */
function DesignSystemMenu({ children }: DesignSystemMenuProps) {
  return <ul>{children}</ul>;
}

// With these definitions, all of the following work:

const menu1 = (
  <DesignSystemMenu>
    <DesignSystemMenuItem />
  </DesignSystemMenu>
);

const menu2 = (
  <DesignSystemMenu>
    <DesignSystemMenuItem />
    <DesignSystemMenuItem />
  </DesignSystemMenu>
);

const menu3 = (
  <DesignSystemMenu>
    {[
      <DesignSystemMenuItem />,
      <DesignSystemMenuItem />,
    ]}
    <DesignSystemMenuItem />
  </DesignSystemMenu>
);

/**
 * @component
 * @renders {DesignSystemMenuItem}
 */
function ProductMenuItem() {
  return <DesignSystemMenuItem />;
}

const menu4 = (
  <DesignSystemMenu>
    {[
      <ProductMenuItem />,
      <DesignSystemMenuItem />,
    ]}
    <DesignSystemMenuItem />
  </DesignSystemMenu>
);
```

### Transparent Components

Components can be "transparent": a generic component whose render type is one of its type parameters propagates the render type of whatever is passed in:

```tsx
import * as React from "react";

/**
 * @component
 * @renders {T}
 */
function TransparentComponent<T extends React.ReactNode>({ children }: { children: T }) {
  // .. do something
  return children;
}

/**
 * @component
 */
function Header({ text }: { text: string }) {
  return <h1>{text}</h1>;
}

/**
 * @component
 * @renders {Header}
 */
function InstagramHeader() {
  return <Header text="Instagram" />;
}

interface LayoutProps {
  /**
   * @renders {Header}
   */
  header: React.ReactElement;
}

/**
 * @component
 */
function Layout({ header }: LayoutProps) {
  return <div>{header}</div>;
}

/**
 * @component
 */
function Page() {
  const wrappedHeader = (
    <TransparentComponent>
      <InstagramHeader />
    </TransparentComponent>
  );
  return <Layout header={wrappedHeader} />; // Ok!
}
```

### Subtyping Behavior

All render types are subtypes of both `React.ReactNode` and `React.ReactElement`. Among the variants, `@renders {T}` is a subtype of `@renders {?T}`, and `@renders {?T}` is a subtype of `@renders {...T}`:

```tsx
import * as React from "react";

/**
 * @component
 */
function Header() {
  return <h1>Hello Header!</h1>;
}

/** @renders {Header} */
declare const rendersHeader: React.ReactElement;

/** @renders {?Header} */
declare const rendersMaybeHeader: React.ReactNode;

/** @renders {...Header} */
declare const rendersHeaderList: React.ReactNode;

// All render types are assignable to React.ReactNode:
const a: React.ReactNode = rendersHeader;
const b: React.ReactNode = rendersMaybeHeader;
const c: React.ReactNode = rendersHeaderList;

// A narrower render type is assignable to a wider one:
const d: typeof rendersMaybeHeader = rendersHeader; // Ok: `renders {T}` <: `renders {?T}`
const e: typeof rendersHeaderList = rendersHeader; // Ok: `renders {T}` <: `renders {...T}`
const f: typeof rendersHeaderList = rendersMaybeHeader; // Ok: `renders {?T}` <: `renders {...T}`

// ...but not the other way around:
const g: typeof rendersHeader = rendersMaybeHeader; // ERROR: a value that renders nothing does not render Header [incompatible-type]
const h: typeof rendersHeader = rendersHeaderList; // ERROR: an array does not render Header [incompatible-type]
const i: typeof rendersMaybeHeader = rendersHeaderList; // ERROR: an array does not render Header [incompatible-type]
```

## Disclaimer

This project is not affiliated with Meta Corporation or [facebook/react](https://github.com/facebook/react) project or team, nor is it endorsed or sponsored by them.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
