---
name: "Project Name"
version: "0.1.0"
description: "A short description of the product, audience, and core user goal."

# -------------------------------------------------------------------
# DESIGN SYSTEM BASIS
# -------------------------------------------------------------------
# This template follows a Material Design 3-inspired structure:
# - Role-based color tokens
# - Type scale tokens
# - Shape, spacing, elevation, and motion tokens
# - Accessible interaction states
# - Component-level guidance
#
# Replace placeholder values with your product's actual identity.
# Prefer semantic token names over hardcoded usage names.
# Example: use "primary" instead of "blue".
# -------------------------------------------------------------------

design_language:
  basis: "Material Design 3-inspired"
  principles:
    - "Clear"
    - "Accessible"
    - "Responsive"
    - "Consistent"
    - "Human-centered"
  tone:
    visual: "Clean, calm, trustworthy, modern"
    interaction: "Fast, predictable, forgiving"
    content: "Plain language, helpful, concise"

# -------------------------------------------------------------------
# COLOR TOKENS
# -------------------------------------------------------------------
# Material-style color systems use role-based tokens.
# Each color should describe its purpose, not just its appearance.
# -------------------------------------------------------------------

colors:
  source:
    seed: "#6750A4"
    description: "Primary brand seed color. Generate tonal palettes from this if using Material Theme Builder."

  system:
    primary: "#6750A4"
    on_primary: "#FFFFFF"
    primary_container: "#EADDFF"
    on_primary_container: "#21005D"

    secondary: "#625B71"
    on_secondary: "#FFFFFF"
    secondary_container: "#E8DEF8"
    on_secondary_container: "#1D192B"

    tertiary: "#7D5260"
    on_tertiary: "#FFFFFF"
    tertiary_container: "#FFD8E4"
    on_tertiary_container: "#31111D"

    background: "#FFFBFE"
    on_background: "#1C1B1F"

    surface: "#FFFBFE"
    on_surface: "#1C1B1F"

    surface_variant: "#E7E0EC"
    on_surface_variant: "#49454F"

    outline: "#79747E"
    outline_variant: "#CAC4D0"

    error: "#B3261E"
    on_error: "#FFFFFF"
    error_container: "#F9DEDC"
    on_error_container: "#410E0B"

    inverse_surface: "#313033"
    inverse_on_surface: "#F4EFF4"
    inverse_primary: "#D0BCFF"

  states:
    hover_opacity: 0.08
    focus_opacity: 0.12
    pressed_opacity: 0.12
    dragged_opacity: 0.16
    disabled_content_opacity: 0.38
    disabled_container_opacity: 0.12

# -------------------------------------------------------------------
# TYPOGRAPHY TOKENS
# -------------------------------------------------------------------
# Based on Material-style type roles.
# Use role names rather than one-off font sizes.
# -------------------------------------------------------------------

typography:
  font_families:
    brand: "Google Sans, Inter, Roboto, system-ui, sans-serif"
    body: "Roboto, Inter, system-ui, sans-serif"
    mono: "Roboto Mono, monospace"

  type_scale:
    display_large:
      font_family: "{typography.font_families.brand}"
      font_size: "57px"
      line_height: "64px"
      font_weight: 400
      letter_spacing: "-0.25px"

    display_medium:
      font_family: "{typography.font_families.brand}"
      font_size: "45px"
      line_height: "52px"
      font_weight: 400
      letter_spacing: "0px"

    display_small:
      font_family: "{typography.font_families.brand}"
      font_size: "36px"
      line_height: "44px"
      font_weight: 400
      letter_spacing: "0px"

    headline_large:
      font_family: "{typography.font_families.brand}"
      font_size: "32px"
      line_height: "40px"
      font_weight: 400
      letter_spacing: "0px"

    headline_medium:
      font_family: "{typography.font_families.brand}"
      font_size: "28px"
      line_height: "36px"
      font_weight: 400
      letter_spacing: "0px"

    headline_small:
      font_family: "{typography.font_families.brand}"
      font_size: "24px"
      line_height: "32px"
      font_weight: 400
      letter_spacing: "0px"

    title_large:
      font_family: "{typography.font_families.brand}"
      font_size: "22px"
      line_height: "28px"
      font_weight: 400
      letter_spacing: "0px"

    title_medium:
      font_family: "{typography.font_families.body}"
      font_size: "16px"
      line_height: "24px"
      font_weight: 500
      letter_spacing: "0.15px"

    title_small:
      font_family: "{typography.font_families.body}"
      font_size: "14px"
      line_height: "20px"
      font_weight: 500
      letter_spacing: "0.1px"

    body_large:
      font_family: "{typography.font_families.body}"
      font_size: "16px"
      line_height: "24px"
      font_weight: 400
      letter_spacing: "0.5px"

    body_medium:
      font_family: "{typography.font_families.body}"
      font_size: "14px"
      line_height: "20px"
      font_weight: 400
      letter_spacing: "0.25px"

    body_small:
      font_family: "{typography.font_families.body}"
      font_size: "12px"
      line_height: "16px"
      font_weight: 400
      letter_spacing: "0.4px"

    label_large:
      font_family: "{typography.font_families.body}"
      font_size: "14px"
      line_height: "20px"
      font_weight: 500
      letter_spacing: "0.1px"

    label_medium:
      font_family: "{typography.font_families.body}"
      font_size: "12px"
      line_height: "16px"
      font_weight: 500
      letter_spacing: "0.5px"

    label_small:
      font_family: "{typography.font_families.body}"
      font_size: "11px"
      line_height: "16px"
      font_weight: 500
      letter_spacing: "0.5px"

# -------------------------------------------------------------------
# SPACING TOKENS
# -------------------------------------------------------------------
# Use an 8px spacing rhythm for predictable layout.
# -------------------------------------------------------------------

spacing:
  none: "0px"
  xxs: "2px"
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  xxl: "48px"
  xxxl: "64px"

layout:
  grid:
    base_unit: "8px"
    columns_desktop: 12
    columns_tablet: 8
    columns_mobile: 4
    gutter: "{spacing.md}"
    margin_mobile: "{spacing.md}"
    margin_tablet: "{spacing.lg}"
    margin_desktop: "{spacing.xl}"

  breakpoints:
    compact: "0px"
    medium: "600px"
    expanded: "840px"
    large: "1200px"

# -------------------------------------------------------------------
# SHAPE TOKENS
# -------------------------------------------------------------------
# Material-style shape uses purposeful rounding by component role.
# -------------------------------------------------------------------

shape:
  corner:
    none: "0px"
    extra_small: "4px"
    small: "8px"
    medium: "12px"
    large: "16px"
    extra_large: "28px"
    full: "9999px"

# -------------------------------------------------------------------
# ELEVATION TOKENS
# -------------------------------------------------------------------
# Use elevation sparingly to communicate hierarchy.
# Prefer surfaces, spacing, and typography before heavy shadows.
# -------------------------------------------------------------------

elevation:
  level_0:
    box_shadow: "none"
  level_1:
    box_shadow: "0px 1px 2px rgba(0,0,0,0.14), 0px 1px 3px rgba(0,0,0,0.12)"
  level_2:
    box_shadow: "0px 2px 4px rgba(0,0,0,0.14), 0px 3px 6px rgba(0,0,0,0.12)"
  level_3:
    box_shadow: "0px 4px 8px rgba(0,0,0,0.14), 0px 6px 12px rgba(0,0,0,0.12)"
  level_4:
    box_shadow: "0px 6px 10px rgba(0,0,0,0.14), 0px 8px 16px rgba(0,0,0,0.12)"
  level_5:
    box_shadow: "0px 8px 12px rgba(0,0,0,0.14), 0px 12px 24px rgba(0,0,0,0.12)"

# -------------------------------------------------------------------
# MOTION TOKENS
# -------------------------------------------------------------------
# Motion should clarify cause and effect.
# Avoid decorative motion that slows users down.
# -------------------------------------------------------------------

motion:
  duration:
    short_1: "50ms"
    short_2: "100ms"
    short_3: "150ms"
    medium_1: "250ms"
    medium_2: "300ms"
    long_1: "400ms"
    long_2: "500ms"

  easing:
    standard: "cubic-bezier(0.2, 0.0, 0, 1.0)"
    emphasized: "cubic-bezier(0.2, 0.0, 0, 1.0)"
    decelerate: "cubic-bezier(0.0, 0.0, 0.0, 1.0)"
    accelerate: "cubic-bezier(0.3, 0.0, 1.0, 1.0)"

# -------------------------------------------------------------------
# COMPONENT TOKENS
# -------------------------------------------------------------------

components:
  button:
    height: "40px"
    min_width: "64px"
    padding_horizontal: "24px"
    shape: "{shape.corner.full}"
    typography: "{typography.type_scale.label_large}"
    primary:
      container_color: "{colors.system.primary}"
      content_color: "{colors.system.on_primary}"
    secondary:
      container_color: "{colors.system.secondary_container}"
      content_color: "{colors.system.on_secondary_container}"
    text:
      container_color: "transparent"
      content_color: "{colors.system.primary}"

  card:
    container_color: "{colors.system.surface}"
    content_color: "{colors.system.on_surface}"
    shape: "{shape.corner.medium}"
    padding: "{spacing.md}"
    elevation: "{elevation.level_1}"

  text_field:
    height: "56px"
    container_color: "{colors.system.surface}"
    content_color: "{colors.system.on_surface}"
    label_color: "{colors.system.on_surface_variant}"
    outline_color: "{colors.system.outline}"
    focus_outline_color: "{colors.system.primary}"
    error_outline_color: "{colors.system.error}"
    shape: "{shape.corner.extra_small}"

  dialog:
    container_color: "{colors.system.surface}"
    content_color: "{colors.system.on_surface}"
    shape: "{shape.corner.extra_large}"
    padding: "{spacing.lg}"
    elevation: "{elevation.level_3}"

  navigation:
    active_color: "{colors.system.primary}"
    inactive_color: "{colors.system.on_surface_variant}"
    container_color: "{colors.system.surface}"

# -------------------------------------------------------------------
# ACCESSIBILITY REQUIREMENTS
# -------------------------------------------------------------------
# Material accessibility guidance emphasizes structure, color,
# contrast, flow, and accessible component behavior.
# -------------------------------------------------------------------

accessibility:
  contrast:
    minimum_body_text: "4.5:1"
    minimum_large_text: "3:1"
    minimum_ui_components: "3:1"
  focus:
    visible_focus_required: true
    focus_indicator: "Use a clearly visible outline or state change."
  touch_targets:
    minimum_size: "48px"
    minimum_spacing: "8px"
  text:
    allow_text_scaling: true
    avoid_text_in_images: true
  motion:
    respect_reduced_motion: true
  semantics:
    require_labels_for_icon_buttons: true
    require_alt_text_for_informative_images: true
    decorative_images_should_be_hidden: true

# -------------------------------------------------------------------
# CONTENT STYLE
# -------------------------------------------------------------------

content:
  voice:
    - "Clear"
    - "Helpful"
    - "Direct"
    - "Human"
  rules:
    - "Use plain language."
    - "Prefer verbs in action labels."
    - "Avoid vague button text like Submit, Continue, or Click here when a more specific action exists."
    - "Explain errors with what happened, why it happened, and how to fix it."
    - "Do not blame the user."
  examples:
    good_cta: "Save plan"
    bad_cta: "Submit"
    good_error: "Enter a valid email address, like name@example.com."
    bad_error: "Invalid input."

# -------------------------------------------------------------------
# AI AGENT INSTRUCTIONS
# -------------------------------------------------------------------

ai_instructions:
  general:
    - "Use the tokens in this file before inventing new styles."
    - "Prefer semantic Material-style roles such as primary, surface, error, and outline."
    - "Do not hardcode colors, font sizes, spacing, or shadows unless no token exists."
    - "Use accessible contrast for text and interactive elements."
    - "Generate responsive layouts for compact, medium, and expanded screens."
    - "Preserve consistency across screens and components."
    - "Prioritize usability over visual novelty."

  when_generating_ui:
    - "Use one clear primary action per screen."
    - "Make the current system state visible."
    - "Include loading, empty, success, and error states where relevant."
    - "Use familiar navigation patterns."
    - "Avoid unnecessary decorative elements."
    - "Use progressive disclosure for complex workflows."

  when_generating_code:
    - "Create reusable components."
    - "Map tokens to CSS custom properties, theme variables, or framework theme config."
    - "Keep component names semantic."
    - "Ensure keyboard accessibility."
    - "Add aria-labels for icon-only controls."
    - "Do not remove accessibility attributes during refactors."
---

# Product Overview

Describe the product in one paragraph.

Include:
- Who it is for
- What problem it solves
- What the user is trying to accomplish
- What makes the product trustworthy or useful

Example:

> This product helps people quickly complete an important task with minimal confusion. It should feel clear, reliable, and respectful of the user’s time.

---

# Design Principles

## 1. Clarity over cleverness

The interface should make the next action obvious. Avoid decorative complexity that makes the product harder to understand.

## 2. One primary action per screen

Each screen should have one dominant action. Secondary actions should be visually quieter.

## 3. Make system status visible

Users should always know whether something is loading, saved, completed, failed, or waiting for input.

## 4. Prevent errors before recovery

Use constraints, previews, helpful defaults, and clear validation before showing error messages.

## 5. Use familiar patterns

Prefer standard navigation, form behavior, buttons, cards, dialogs, and feedback patterns.

## 6. Design for accessibility from the start

Accessibility is not a final polish step. It should guide color, layout, typography, motion, semantics, and interaction.

---

# Layout Guidance

## Mobile

- Use a single-column layout.
- Keep primary actions close to the related content.
- Prefer bottom actions only when they remain visible and reachable.
- Avoid dense tables and multi-step forms on small screens.

## Tablet

- Use two-column layouts when they improve comparison or scanning.
- Keep navigation persistent where helpful.
- Avoid spreading related controls too far apart.

## Desktop

- Use a clear content hierarchy.
- Avoid overly wide text lines.
- Use side navigation, panels, or cards only when they support the workflow.
- Keep important actions visible without overwhelming the page.

---

# Interaction Guidance

## Buttons

Use buttons for actions. Use links for navigation.

Button priority:
1. Filled button: main action
2. Tonal or outlined button: secondary action
3. Text button: low-emphasis action

Avoid using more than one filled button in the same decision area.

## Forms

Forms should:
- Use clear labels
- Show validation near the related field
- Preserve entered data after errors
- Explain required fields
- Avoid asking for unnecessary information

## Errors

Every error should explain:
1. What happened
2. Why it happened, if known
3. What the user can do next

## Empty states

Every empty state should include:
- What is missing
- Why it matters
- What action the user can take next

## Loading states

Use loading states when actions take time. Show progress when possible. Do not leave users wondering whether something worked.

---

# Component Guidance

## Cards

Use cards to group related content. Do not use cards only for decoration.

A card should usually include:
- A clear title
- Supporting information
- Optional action
- Optional status

## Dialogs

Use dialogs for focused decisions, confirmations, or short interruptions.

Avoid dialogs for:
- Long forms
- Complex workflows
- Information users need to compare with the main screen

## Navigation

Navigation should reflect the user’s mental model, not the team’s internal structure.

Use:
- Bottom navigation for 3–5 top-level mobile destinations
- Navigation rail or sidebar for larger screens
- Tabs for switching between closely related views

---

# Usability Heuristics

When reviewing generated UI, check against Nielsen’s 10 usability heuristics:

1. Visibility of system status
2. Match between system and the real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognize, diagnose, and recover from errors
10. Help and documentation

For every generated screen, identify:
- One confusing element
- One missing state
- One accessibility risk
- One thing to simplify

---

# Do / Do Not

## Do

- Use semantic design tokens.
- Use clear typography hierarchy.
- Use accessible contrast.
- Show feedback after important actions.
- Design mobile and desktop behavior intentionally.
- Keep screens focused on user goals.
- Use realistic content.

## Do Not

- Invent new colors for every screen.
- Use vague CTAs like “Submit” when the action can be specific.
- Hide important actions in menus.
- Use color as the only way to communicate status.
- Create decorative UI that harms comprehension.
- Generate fake user evidence.
- Treat the first AI output as final design.