# shadcn/ui (2026 Slot) — Full Component List

From Figma file structure (99 pages, 12 groups).

## Page Groups

### Foundation
- Typography, Theming, Spacing, Responsive, Icon, Image, Utility

### Accessibility
- Label, Title, Description

### Actions
- Button, Button Group, Toggle, Toggle Group, Collapsible, Toggle Theme, Kbd

### Layout
- Aspect Ratio, Separator, Resizable, Scroll-area

### Popper (Overlay)
- Menu Item, Dropdown Menu, Context Menu, Menubar, Popover, Command, Dialog, Alert Dialog, Drawer, Sheet

### Forms
- Field, Input, Input Group, Input OTP, Textarea, Slider, File Upload

### Selection
- Select, Combobox, Calendar, Date Picker, Checkbox, Radio Group, Switch

### Navigation
- Sidebar, Navigation Menu, Tabs, TabBar, Breadcrumb, Pagination

### Data Display
- Accordion, Card, Item, Empty, Avatar, Badge, Table, Data Table, Carousel

### Chart
- Area Charts, Bar Charts, Line Charts, Pie Charts, Radar Charts, Radial Charts

### Feedback
- Alert, Spinner, Process, Sonner, Tooltip, Hover Card, Skeleton

## Angular (spartan.ng) Imports

All components available via `@spartan-ng/ui-*-helm` pattern:
- `@spartan-ng/ui-button-helm`
- `@spartan-ng/ui-card-helm`
- `@spartan-ng/ui-dialog-helm`
- etc.

## Naming Convention
```
Figma: f2/[Component]/[Variant]/[State]
Code:  <ui-component> [variant] [size]
```