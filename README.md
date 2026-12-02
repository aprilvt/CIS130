# CIS-130 Lab 7 · Responsive Web Design

Open `index.html` in a browser to start. The site includes Home, Class Meetings, My Project, and My Resume and uses the original teal color scheme and school logo.

## Layout problems in Lab 5

1. At 390 px, the homepage kept its main content and sidebar side by side and produced horizontal scrolling. Lab 7 stacks these areas by default, constrains the width of the main content, and lets the school logo scale while keeping its aspect ratio.
2. The narrow menu still used a horizontal layout, and the Project and Resume links were hidden in the About dropdown until hover or focus. Lab 7 stacks the menu links and displays the submenu inline on narrow screens so its links remain visible without covering the page.

## Breakpoint and navigation

The site uses a mobile-first media query at 768 px. At that width, the homepage has room for a wider main column and a narrower sidebar. The top-level menu changes to a horizontal row at the same breakpoint. About keeps its dropdown on wider screens, where it opens on hover or keyboard focus. Each page marks its own link as current.

## Container query

The Baking and Movie nights cards are in the existing My Hobbies section. They stack when their own panel is narrower than 500 px and sit side by side when the panel reaches 500 px. The cards can remain stacked at 768 px because the sidebar takes up some of the viewport width.

## Chrome testing

All four pages were checked in Chrome using fixed-width viewports. The checks covered horizontal overflow, navigation layout and link targets, current-page indicators, and submenu visibility or keyboard focus. The homepage checks also covered the logo and card positions.

| Viewport | Homepage layout | Navigation | Hobby cards |
| --- | --- | --- | --- |
| 390 px | One column | Vertical with inline submenu | Stacked |
| 768 px | Two columns | Horizontal with dropdown | Stacked |
| 1200 px | Two columns | Horizontal with dropdown | Side by side |
