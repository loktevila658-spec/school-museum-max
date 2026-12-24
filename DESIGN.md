---
name: Школьный музей СОШ №4
description: Терракотово-кремовый музей с оригинальными иллюстрациями и читаемыми историями.
colors:
  clay: "#c53319"
  paper: "#fff4dc"
  ink: "#b72b16"
  cream: "#fff5e0"
  outer: "#eeeae6"
typography:
  display:
    fontFamily: "Roboto, Arial, sans-serif"
    fontSize: "clamp(2.5rem, 6.7vw, 5.6rem)"
    fontWeight: 900
    lineHeight: 1.02
    letterSpacing: "-.025em"
  headline:
    fontFamily: "Roboto, Arial, sans-serif"
    fontSize: "clamp(2rem, 4vw, 3.8rem)"
    fontWeight: 800
    lineHeight: 1.04
    letterSpacing: "-.025em"
  title:
    fontFamily: "Roboto, Arial, sans-serif"
    fontSize: "clamp(1.7rem, 2.4vw, 2.2rem)"
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: "-.02em"
  body:
    fontFamily: "Roboto, Arial, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Roboto, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 700
rounded:
  card: "32px"
  card-mobile: "28px"
  control: "12px"
  exhibition: "16px"
  quiet: "8px"
spacing:
  action-gap: "8px"
  card-gap: "28px"
  page-gutter: "28px"
  page-gutter-mobile: "22px"
components:
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.cream}"
    rounded: "{rounded.control}"
    padding: "10px 18px"
  button-card:
    backgroundColor: "{colors.clay}"
    textColor: "{colors.paper}"
    rounded: "{rounded.control}"
    padding: "10px 18px"
  card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
  exhibition-link:
    backgroundColor: "transparent"
    textColor: "{colors.cream}"
    rounded: "{rounded.exhibition}"
    padding: "15px 20px"
---

# Design System: Школьный музей СОШ №4

## Overview

**Creative North Star: "Школьный музей в терракоте"**

The implemented world follows the user's terracotta-and-cream reference compositions: a warm continuous background, bold sans-serif headings, and pale reading surfaces. Original school, historical illustration, portrait and crest assets anchor the identity. Readable live text replaces tiny raster lettering.

**Key Characteristics:**
- Terracotta canvas with cream type and cream reading cards.
- Local Roboto throughout, including bold display type and the outlined school number.
- Original museum imagery, generous rounded cards and restrained line borders.

## Colors

### Primary
- **Terracotta (clay):** the application canvas and filled card actions.
- **Deep terracotta (ink):** text and controls on cream reading surfaces.

### Neutral
- **Warm paper (paper):** reading cards, author body and audio player.
- **Light cream (cream):** canvas headings, navigation and outline controls.
- **Outer stone (outer):** desktop space beyond the centered application shell.

**The Surface Pair Rule.** Use cream on terracotta and deep terracotta on paper; keep the two reading contexts consistent.

## Typography

All roles use the bundled variable Roboto with Arial and sans-serif fallbacks. There is no serif heading face. The frontmatter records the implemented default hierarchy; the home display changes to `clamp(2.3rem, 9vw, 3.5rem)` below 640px. Card titles become 27px there. Reading paragraphs use the body role and a maximum measure of 68ch.

The home title is uppercase, heavy and compact. Its school-number line uses weight 500, transparent fill and a 1px cream stroke. Exhibition titles are bold; home navigation uses a lighter weight of 300. Keep Russian text as selectable HTML.

## Layout

A centered application shell has a maximum width of 1080px. Default horizontal gutters use the page-gutter token; below 640px they use the mobile token. At 1200px and above the shell gains 24px outer vertical margins, 44px horizontal padding and rounded outer corners.

The header holds the original crest at left and a 48px menu toggle at right. Its height is 92px, or 80px on mobile. Main content follows in normal document flow. The footer is a simple line-separated row, wrapping on narrow screens.

Reading cards form two equal columns with the card-gap spacing, becoming one column below 640px. Home links and school imagery use a two-column composition, stacking below that same breakpoint. Exhibition navigation is a centered list up to 680px wide; the author card is up to 740px and quiz up to 700px.

Safe-area insets protect the top shell and bottom footer/player. The fixed player reserves additional bottom space when open. There is no sticky bottom navigation.

## Elevation & Depth

The interface is flat by default. Cream surfaces and thin translucent cream dividers establish grouping. The fixed audio player alone casts a soft upward shadow (`0 -8px 35px #52120733`) to distinguish its overlay from the page. Links and buttons change background over 150ms ease-out only when reduced motion is not requested; there is no ornamental animation.

## Shapes

Cards use the card radius, reduced to the mobile radius on narrow screens; images clip to that silhouette. The author card retains a 32px radius. The school illustration keeps square top corners and rounded lower corners. Controls are softly rectangular, with 1px borders where outlined. The home link rows and footer use rules rather than boxed panels.

## Components

### Buttons

Filled terracotta actions belong inside cream reading cards. General actions use transparent backgrounds and current-color borders. Both have a minimum height of 44px. Card actions use 14px bold text; the filled hover becomes darker terracotta (`#a12612`). Outline actions gain a translucent cream wash on hover. Keyboard focus is a 3px current-color outline, offset 5px.

### Cards / Containers

Each card starts with its original illustration or portrait, followed by a title, compact wrapping action row and the first paragraph. Remaining paragraphs expand in place through Подробнее / Свернуть, with a matching expanded state. Body padding is 22px 24px 28px by default and 20px 20px 24px below 640px. Cards without a supplied recording show a short availability message and omit the listening action.

### Navigation

The menu opens below the header in document flow; active and hovered links receive a translucent cream background. The crest links home. Home links are large, light-weight text with original arrow imagery and thin dividers. Exhibition links are centered outlined rounded rectangles with a minimum height of 60px, adjusted to 58px on mobile. Back links are underlined rules with a minimum 44px hit area.

### Author

Use the supplied author portrait centered on terracotta above a cream biography body. Preserve its natural proportions and the distinct author composition rather than turning it into a generic historical card.

### Audio player

A single fixed cream player opens when a listening action is selected. It contains the track title, native audio controls, a close button and a status/error message. Changing cards switches the same audio element; pause does not hide the player. It stays available across routes until closed. It is absent before the first listening action. On wide screens it floats 24px above the bottom with rounded corners.

### Quiz

Answers are full-width outline buttons with left-aligned text, a minimum 60px height and 12px gaps. A selected answer changes to paper with ink text; submitted answers disable while retaining full opacity. A thin progress line, immediate explanation, next action, large final score and answer review express progress without a separate dashboard design.

## Do's and Don'ts

### Do:
- **Do** preserve the original crest, school illustration, portraits and historical compositions.
- **Do** keep readable live text, visible focus, expanded states and at least 44px action targets.
- **Do** preserve the single/two-column reading grid and original home hierarchy.

### Don't:
- **Don't** introduce serif typography or replace the outlined school number with a filled line.
- **Don't** add sticky bottom navigation or permanently show the audio player before listening.
- **Don't** substitute invented historical photographs for the supplied illustrations and portraits.
