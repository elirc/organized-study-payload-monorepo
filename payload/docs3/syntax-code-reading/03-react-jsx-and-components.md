# React, JSX, And Components

## Client Component Directive

```tsx
'use client'
// This file uses client-only behavior such as useState and browser events.
```

Source: [packages/ui/src/elements/Button/index.tsx:1-1].

## Component As Function

```tsx
export const Button: React.FC<Props> = (props) => {
  // Button is a function.
  // React calls it with props.
  // It returns JSX.
}
```

Source: [packages/ui/src/elements/Button/index.tsx:59-59].

## Props Destructuring With Defaults

```tsx
const {
  type = 'button',
  buttonStyle = 'primary',
  el = 'button',
  iconPosition = 'right',
  margin = true,
  size = 'medium',
} = props
// If props.type is undefined, type becomes "button".
// If props.margin is undefined, margin becomes true.
```

Source: [packages/ui/src/elements/Button/index.tsx:59-85].

## Conditional Rendering

```tsx
{tooltip && (
  <Tooltip className={`${baseClass}__tooltip`} show={showTooltip}>
    {tooltip}
  </Tooltip>
)}
// If tooltip is truthy, render Tooltip.
// If tooltip is undefined/null/false, render nothing.
```

Source: [packages/ui/src/elements/Button/index.tsx:34-40].

```tsx
{children && <span className={`${baseClass}__label`}>{children}</span>}
// Render the label span only when children exists.
```

Source: [packages/ui/src/elements/Button/index.tsx:46-48].

## Dynamic Component Variables

```tsx
const BuiltInIcon = typeof icon === 'string' ? icons[icon] : undefined
// If icon is a string like "plus", look up the matching component in icons.

{BuiltInIcon && <BuiltInIcon size={24} />}
// JSX can render a component stored in a variable.
```

Source: [packages/ui/src/elements/Button/index.tsx:18-31] and [packages/ui/src/elements/Button/index.tsx:48-52].

## Polymorphic Elements

```tsx
switch (el) {
  case 'anchor':
    buttonElement = <a {...buttonProps} href={!isDisabled ? url : undefined}>...</a>
    break

  case 'link':
    buttonElement = <Link {...buttonProps} href={to || url} prefetch={false}>...</Link>
    break

  default:
    const Tag = el
    buttonElement = <Tag ref={ref} {...buttonProps}>...</Tag>
    break
}
// The same Button component can render as <a>, a Next-style Link, or another tag.
```

Source: [packages/ui/src/elements/Button/index.tsx:144-198].

## Spreading Props Into JSX

```tsx
<a
  {...buttonProps}
  href={!isDisabled ? url : undefined}
  ref={ref as React.RefObject<HTMLAnchorElement>}
>
```

Source: [packages/ui/src/elements/Button/index.tsx:147-158].

Syntax meaning:

- `{...buttonProps}` copies all properties of `buttonProps` onto the JSX element.
- `href={!isDisabled ? url : undefined}` omits the href when disabled.
- `ref={ref as React.RefObject<HTMLAnchorElement>}` tells TypeScript the ref points at an anchor element.

## Exercise

Open `packages/ui/src/graphics/Account/index.tsx` lines 11-32.

Rewrite this in plain English:

```tsx
if (!user?.email || avatar === 'default') {
  return <DefaultAccountIcon active={isOnAccountPage} />
}
if (avatar === 'gravatar') {
  return <GravatarAccountIcon />
}
```

Self-grade:

- If there is no user email, or the config asks for the default avatar, show the default account icon.
- Pass `active={isOnAccountPage}` so the icon can style itself for the account page.
- If config asks for Gravatar and a user email exists, show the Gravatar icon [packages/ui/src/graphics/Account/index.tsx:22-31].

