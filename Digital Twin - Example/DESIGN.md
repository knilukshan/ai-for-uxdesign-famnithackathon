---
name: "HarborTwin"
version: "0.1.0"
description: "A digital twin interface for harbor operations teams to monitor vessels, berths, cargo movement, weather, equipment, and operational risks in near real time."

design_language:
  basis: "Material Design 3-inspired operational dashboard"
  product_type: "Digital twin dashboard"
  domain: "Harbor and port operations"
  primary_users:
    - "Port operations managers"
    - "Harbor masters"
    - "Berth planners"
    - "Crane and terminal coordinators"
    - "Safety and incident response teams"
  operating_context:
    - "High-density information environment"
    - "Time-sensitive operational decisions"
    - "Large-screen control room use"
    - "Tablet use during field inspections"
    - "Occasional mobile use for alerts and approvals"

tone:
  visual: "Calm, technical, trustworthy, precise"
  interaction: "Fast, predictable, status-driven"
  content: "Clear, direct, operational, non-alarmist"

# -------------------------------------------------------------------
# CORE PRODUCT GOALS
# -------------------------------------------------------------------

product_goals:
  - "Help operators understand the current state of the harbor at a glance."
  - "Make vessel, berth, cargo, weather, and equipment status easy to monitor."
  - "Highlight conflicts, delays, safety risks, and operational bottlenecks early."
  - "Support fast decision-making without overwhelming users."
  - "Provide a clear connection between the live map, data panels, and alerts."

success_metrics:
  - "Operators can identify critical harbor issues within 30 seconds."
  - "Users can locate a vessel, berth, or alert in under 3 clicks."
  - "Critical alerts are visible without relying only on color."
  - "The interface remains readable on control-room displays and tablets."
  - "Users can distinguish live data, predicted data, and simulated data."

# -------------------------------------------------------------------
# COLOR TOKENS
# -------------------------------------------------------------------
# Use color semantically. Harbor operations depend heavily on status,
# so color must communicate meaning consistently.
# Never rely on color alone; pair color with labels, icons, or patterns.
# -------------------------------------------------------------------

colors:
  source:
    seed: "#0B4F6C"
    description: "Deep harbor blue used as the primary brand and navigation color."

  system:
    primary: "#0B4F6C"
    on_primary: "#FFFFFF"
    primary_container: "#C7EAF5"
    on_primary_container: "#002533"

    secondary: "#2F5D62"
    on_secondary: "#FFFFFF"
    secondary_container: "#D2E7EA"
    on_secondary_container: "#0A2225"

    tertiary: "#705D00"
    on_tertiary: "#FFFFFF"
    tertiary_container: "#FFE680"
    on_tertiary_container: "#231B00"

    background: "#F7FAFC"
    on_background: "#111827"

    surface: "#FFFFFF"
    on_surface: "#1F2937"

    surface_variant: "#E6EEF2"
    on_surface_variant: "#42515A"

    outline: "#6B7A86"
    outline_variant: "#C8D3DA"

    error: "#B42318"
    on_error: "#FFFFFF"
    error_container: "#FDE3DF"
    on_error_container: "#410002"

    inverse_surface: "#1F2937"
    inverse_on_surface: "#F9FAFB"
    inverse_primary: "#9BD8EA"

  operational_status:
    normal: "#1F7A4D"
    on_normal: "#FFFFFF"
    normal_container: "#D8F3E4"
    on_normal_container: "#053B22"

    warning: "#B7791F"
    on_warning: "#FFFFFF"
    warning_container: "#FFF3CD"
    on_warning_container: "#3D2700"

    critical: "#B42318"
    on_critical: "#FFFFFF"
    critical_container: "#FDE3DF"
    on_critical_container: "#410002"

    delayed: "#8A4F00"
    on_delayed: "#FFFFFF"
    delayed_container: "#FFE8C2"
    on_delayed_container: "#2D1600"

    offline: "#64748B"
    on_offline: "#FFFFFF"
    offline_container: "#E2E8F0"
    on_offline_container: "#1E293B"

    simulated: "#5B5FC7"
    on_simulated: "#FFFFFF"
    simulated_container: "#E0E0FF"
    on_simulated_container: "#191A5E"

  map_layers:
    water: "#D8EEF7"
    land: "#EDF2F7"
    berth: "#94A3B8"
    restricted_zone: "#F59E0B"
    safety_zone: "#EF4444"
    vessel_active: "#0B4F6C"
    vessel_waiting: "#B7791F"
    vessel_delayed: "#B42318"
    route_planned: "#5B5FC7"
    route_actual: "#1F7A4D"

  data_confidence:
    live: "#1F7A4D"
    predicted: "#5B5FC7"
    simulated: "#B7791F"
    stale: "#64748B"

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

typography:
  font_families:
    brand: "Google Sans, Inter, Roboto, system-ui, sans-serif"
    body: "Roboto, Inter, system-ui, sans-serif"
    mono: "Roboto Mono, ui-monospace, monospace"

  type_scale:
    display_large:
      font_family: "{typography.font_families.brand}"
      font_size: "48px"
      line_height: "56px"
      font_weight: 500
      letter_spacing: "-0.25px"

    headline_large:
      font_family: "{typography.font_families.brand}"
      font_size: "32px"
      line_height: "40px"
      font_weight: 500
      letter_spacing: "0px"

    headline_medium:
      font_family: "{typography.font_families.brand}"
      font_size: "28px"
      line_height: "36px"
      font_weight: 500
      letter_spacing: "0px"

    title_large:
      font_family: "{typography.font_families.brand}"
      font_size: "22px"
      line_height: "28px"
      font_weight: 500
      letter_spacing: "0px"

    title_medium:
      font_family: "{typography.font_families.body}"
      font_size: "16px"
      line_height: "24px"
      font_weight: 600
      letter_spacing: "0.15px"

    title_small:
      font_family: "{typography.font_families.body}"
      font_size: "14px"
      line_height: "20px"
      font_weight: 600
      letter_spacing: "0.1px"

    body_large:
      font_family: "{typography.font_families.body}"
      font_size: "16px"
      line_height: "24px"
      font_weight: 400
      letter_spacing: "0.25px"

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
      font_weight: 600
      letter_spacing: "0.1px"

    label_medium:
      font_family: "{typography.font_families.body}"
      font_size: "12px"
      line_height: "16px"
      font_weight: 600
      letter_spacing: "0.5px"

    data_large:
      font_family: "{typography.font_families.mono}"
      font_size: "28px"
      line_height: "36px"
      font_weight: 600
      letter_spacing: "-0.25px"

    data_medium:
      font_family: "{typography.font_families.mono}"
      font_size: "16px"
      line_height: "24px"
      font_weight: 500
      letter_spacing: "0px"

    data_small:
      font_family: "{typography.font_families.mono}"
      font_size: "12px"
      line_height: "16px"
      font_weight: 500
      letter_spacing: "0px"

# -------------------------------------------------------------------
# SPACING, LAYOUT, AND RESPONSIVENESS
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
    desktop_columns: 12
    tablet_columns: 8
    mobile_columns: 4
    gutter: "{spacing.md}"
    margin_mobile: "{spacing.md}"
    margin_tablet: "{spacing.lg}"
    margin_desktop: "{spacing.xl}"

  breakpoints:
    compact: "0px"
    medium: "600px"
    expanded: "840px"
    large: "1200px"
    control_room: "1600px"

  dashboard_regions:
    global_header:
      height: "64px"
      purpose: "System identity, current time, data freshness, global search, user actions."
    left_navigation:
      width_expanded: "280px"
      width_collapsed: "72px"
      purpose: "Primary modules and operational views."
    map_canvas:
      min_height: "560px"
      purpose: "Main harbor digital twin visualization."
    right_inspector:
      width: "360px"
      purpose: "Selected vessel, berth, crane, cargo, or alert details."
    bottom_timeline:
      height: "120px"
      purpose: "Past, current, predicted, and simulated operational timeline."

shape:
  corner:
    none: "0px"
    extra_small: "4px"
    small: "8px"
    medium: "12px"
    large: "16px"
    extra_large: "24px"
    full: "9999px"

elevation:
  level_0:
    box_shadow: "none"
  level_1:
    box_shadow: "0px 1px 2px rgba(15, 23, 42, 0.08), 0px 1px 3px rgba(15, 23, 42, 0.08)"
  level_2:
    box_shadow: "0px 4px 8px rgba(15, 23, 42, 0.10)"
  level_3:
    box_shadow: "0px 8px 16px rgba(15, 23, 42, 0.12)"
  level_4:
    box_shadow: "0px 12px 24px rgba(15, 23, 42, 0.14)"

motion:
  duration:
    instant: "0ms"
    short: "120ms"
    medium: "240ms"
    long: "400ms"
  easing:
    standard: "cubic-bezier(0.2, 0.0, 0, 1.0)"
    decelerate: "cubic-bezier(0.0, 0.0, 0.0, 1.0)"
    accelerate: "cubic-bezier(0.3, 0.0, 1.0, 1.0)"
  rules:
    - "Use motion to clarify changes in map state, selected objects, panel transitions, and alert updates."
    - "Avoid decorative animation in operational dashboards."
    - "Respect reduced motion preferences."
    - "Critical alerts should not depend on animation alone."

# -------------------------------------------------------------------
# COMPONENT TOKENS
# -------------------------------------------------------------------

components:
  app_header:
    height: "{layout.dashboard_regions.global_header.height}"
    container_color: "{colors.system.primary}"
    content_color: "{colors.system.on_primary}"
    typography: "{typography.type_scale.title_medium}"
    required_elements:
      - "Product name"
      - "Current harbor local time"
      - "Live data status"
      - "Global search"
      - "User profile or role"

  navigation_rail:
    width_collapsed: "{layout.dashboard_regions.left_navigation.width_collapsed}"
    width_expanded: "{layout.dashboard_regions.left_navigation.width_expanded}"
    container_color: "{colors.system.surface}"
    active_container_color: "{colors.system.primary_container}"
    active_content_color: "{colors.system.on_primary_container}"
    inactive_content_color: "{colors.system.on_surface_variant}"

  map_canvas:
    background_color: "{colors.map_layers.water}"
    land_color: "{colors.map_layers.land}"
    vessel_active_color: "{colors.map_layers.vessel_active}"
    vessel_waiting_color: "{colors.map_layers.vessel_waiting}"
    vessel_delayed_color: "{colors.map_layers.vessel_delayed}"
    route_planned_color: "{colors.map_layers.route_planned}"
    route_actual_color: "{colors.map_layers.route_actual}"
    selected_object_outline: "3px solid {colors.system.primary}"
    show_scale: true
    show_north_indicator: true
    show_layer_controls: true

  status_chip:
    shape: "{shape.corner.full}"
    padding: "4px 10px"
    typography: "{typography.type_scale.label_medium}"
    statuses:
      normal:
        container_color: "{colors.operational_status.normal_container}"
        content_color: "{colors.operational_status.on_normal_container}"
      warning:
        container_color: "{colors.operational_status.warning_container}"
        content_color: "{colors.operational_status.on_warning_container}"
      critical:
        container_color: "{colors.operational_status.critical_container}"
        content_color: "{colors.operational_status.on_critical_container}"
      delayed:
        container_color: "{colors.operational_status.delayed_container}"
        content_color: "{colors.operational_status.on_delayed_container}"
      offline:
        container_color: "{colors.operational_status.offline_container}"
        content_color: "{colors.operational_status.on_offline_container}"
      simulated:
        container_color: "{colors.operational_status.simulated_container}"
        content_color: "{colors.operational_status.on_simulated_container}"

  metric_card:
    container_color: "{colors.system.surface}"
    content_color: "{colors.system.on_surface}"
    shape: "{shape.corner.medium}"
    padding: "{spacing.md}"
    elevation: "{elevation.level_1}"
    title_typography: "{typography.type_scale.label_large}"
    value_typography: "{typography.type_scale.data_large}"
    supporting_typography: "{typography.type_scale.body_small}"

  inspector_panel:
    width: "{layout.dashboard_regions.right_inspector.width}"
    container_color: "{colors.system.surface}"
    content_color: "{colors.system.on_surface}"
    shape: "{shape.corner.none}"
    elevation: "{elevation.level_2}"
    sections:
      - "Overview"
      - "Current status"
      - "Predictions"
      - "Linked assets"
      - "Actions"
      - "Audit trail"

  alert_card:
    container_color: "{colors.operational_status.warning_container}"
    critical_container_color: "{colors.operational_status.critical_container}"
    content_color: "{colors.operational_status.on_warning_container}"
    critical_content_color: "{colors.operational_status.on_critical_container}"
    shape: "{shape.corner.medium}"
    padding: "{spacing.md}"
    elevation: "{elevation.level_2}"
    required_elements:
      - "Severity"
      - "Affected object"
      - "Time detected"
      - "Recommended action"
      - "Acknowledge button"
      - "Escalate or assign button"

  timeline:
    height: "{layout.dashboard_regions.bottom_timeline.height}"
    past_color: "{colors.system.outline_variant}"
    now_marker_color: "{colors.system.primary}"
    predicted_color: "{colors.data_confidence.predicted}"
    simulated_color: "{colors.data_confidence.simulated}"

  button:
    height: "40px"
    min_width: "64px"
    shape: "{shape.corner.full}"
    padding_horizontal: "24px"
    typography: "{typography.type_scale.label_large}"
    primary:
      container_color: "{colors.system.primary}"
      content_color: "{colors.system.on_primary}"
    secondary:
      container_color: "{colors.system.secondary_container}"
      content_color: "{colors.system.on_secondary_container}"
    danger:
      container_color: "{colors.system.error}"
      content_color: "{colors.system.on_error}"
    text:
      container_color: "transparent"
      content_color: "{colors.system.primary}"

# -------------------------------------------------------------------
# ACCESSIBILITY REQUIREMENTS
# -------------------------------------------------------------------

accessibility:
  contrast:
    minimum_body_text: "4.5:1"
    minimum_large_text: "3:1"
    minimum_ui_components: "3:1"

  touch_targets:
    minimum_size: "48px"
    minimum_spacing: "8px"

  keyboard:
    all_interactive_elements_focusable: true
    visible_focus_required: true
    map_objects_keyboard_selectable: true
    escape_closes_overlays: true

  screen_reader:
    require_labels_for_icon_buttons: true
    require_alt_text_for_meaningful_images: true
    map_objects_must_have_accessible_names: true
    alerts_must_be_announced: true

  color:
    never_use_color_alone_for_status: true
    pair_status_with_label_or_icon: true

  motion:
    respect_reduced_motion: true
    do_not_flash_critical_alerts: true

# -------------------------------------------------------------------
# CONTENT STYLE
# -------------------------------------------------------------------

content:
  voice:
    - "Precise"
    - "Calm"
    - "Operational"
    - "Trustworthy"
    - "Action-oriented"

  rules:
    - "Use plain language."
    - "Avoid dramatic or alarmist copy."
    - "Use exact times, locations, vessel IDs, berth numbers, and status labels."
    - "Distinguish observed, predicted, and simulated data."
    - "Write action labels as verbs."
    - "Do not use vague labels such as Submit, OK, or Continue when a more specific action is possible."

  examples:
    good_alert: "Berth 4 conflict predicted in 18 minutes."
    bad_alert: "Problem detected."
    good_cta: "Assign tugboat"
    bad_cta: "Submit"
    good_status: "Live data updated 12 seconds ago"
    bad_status: "Updated recently"

# -------------------------------------------------------------------
# AI AGENT INSTRUCTIONS
# -------------------------------------------------------------------

ai_instructions:
  general:
    - "Design for harbor operations teams working under time pressure."
    - "Prioritize clarity, status visibility, and fast decision-making."
    - "Use the design tokens in this file before inventing new styles."
    - "Use semantic status colors consistently."
    - "Never rely on color alone to communicate risk, delay, or status."
    - "Always distinguish live, predicted, and simulated data."
    - "Use realistic harbor terminology such as vessel, berth, ETA, ETD, cargo, crane, tugboat, draft, tide, wind, queue, and restriction zone."
    - "Avoid playful visuals that reduce trust in operational contexts."
    - "Do not create decorative dashboard widgets that do not support decisions."

  when_generating_ui:
    - "Start with a map-based overview for large-screen dashboard views."
    - "Include a right-side inspector panel when an object is selected."
    - "Include status chips for vessels, berths, cranes, and alerts."
    - "Show data freshness clearly in the header."
    - "Provide loading, empty, stale-data, offline, and critical-alert states."
    - "Use progressive disclosure for complex operational data."
    - "Keep the most urgent alerts visible without blocking all work."
    - "For mobile, prioritize alerts, assigned tasks, and object details over full map complexity."

  when_generating_code:
    - "Create reusable components for map layers, status chips, metric cards, alert cards, timeline, and inspector panels."
    - "Use design tokens as CSS variables or theme values."
    - "Ensure keyboard navigation for all panels, filters, and alerts."
    - "Use accessible labels for icon-only map controls."
    - "Keep simulated data clearly marked in code and UI."
---

# Product Overview

HarborTwin is a digital twin dashboard for harbor and port operations teams. It gives operators a shared, near-real-time view of vessels, berths, cargo movement, cranes, weather, restrictions, and operational risks.

The interface should help users answer five questions quickly:

1. What is happening in the harbor right now?
2. What is likely to happen soon?
3. Which vessels, berths, or assets need attention?
4. What action should be taken next?
5. Is this information live, predicted, simulated, or stale?

The product should feel calm, precise, and trustworthy. It should not feel like a generic analytics dashboard or a decorative smart-city demo.

---

# Primary User Scenarios

## Scenario 1: Monitor harbor status

A harbor operations manager opens the dashboard during a busy shift. They need to quickly understand vessel traffic, berth occupancy, cargo movement, active alerts, and weather conditions.

The interface should prioritize:
- Live map overview
- Critical alerts
- Vessel and berth status
- Data freshness
- Weather and tide risk

## Scenario 2: Resolve a berth conflict

A predicted delay creates a conflict between an incoming vessel and a currently docked vessel.

The interface should help the user:
- Identify affected vessels
- Understand ETA, ETD, and berth availability
- Compare possible actions
- Assign or escalate the issue
- Track whether the conflict is resolved

## Scenario 3: Inspect a vessel

A user selects a vessel from the map or search.

The inspector panel should show:
- Vessel name and ID
- Current location
- Status
- ETA and ETD
- Assigned berth
- Cargo type
- Required services
- Related alerts
- Data freshness

## Scenario 4: Run a simulation

A planner tests what happens if a vessel is delayed by 45 minutes or if a crane goes offline.

The interface should:
- Clearly enter simulation mode
- Mark all simulated values
- Allow comparison with live state
- Prevent simulated data from being mistaken for live operations

---

# Information Architecture

Main navigation should include:

1. **Overview**
   - Live harbor map
   - Key operational metrics
   - Active alerts

2. **Vessels**
   - Arrivals
   - Departures
   - Waiting queue
   - Delayed vessels

3. **Berths**
   - Occupancy
   - Scheduled usage
   - Conflicts
   - Restrictions

4. **Cargo**
   - Cargo movement
   - Yard status
   - Throughput
   - Bottlenecks

5. **Equipment**
   - Cranes
   - Tugboats
   - Gates
   - Sensors

6. **Weather & Conditions**
   - Wind
   - Tide
   - Visibility
   - Warnings

7. **Simulations**
   - Scenario planning
   - Predicted impacts
   - Comparison with live state

8. **Reports**
   - Shift summary
   - Incident log
   - Performance metrics

---

# Key Screens

## 1. Live Harbor Overview

Purpose:
Give users a real-time operational snapshot.

Required elements:
- Harbor map
- Vessel markers
- Berth occupancy
- Active alerts
- Current weather
- Tide and wind indicators
- Data freshness
- Timeline scrubber
- Layer controls
- Global search

Primary action:
- "Review alerts"

Secondary actions:
- "Search vessel"
- "Open simulation"
- "Filter layers"

States:
- Live
- Stale data
- Sensor offline
- No active alerts
- Critical alert

---

## 2. Vessel Inspector

Purpose:
Show detailed information about a selected vessel.

Required elements:
- Vessel name
- Vessel ID or IMO number
- Current status
- Location
- Speed and heading, if relevant
- ETA
- ETD
- Assigned berth
- Cargo type
- Required services
- Related alerts
- Linked timeline events

Primary action:
- "Update assignment" or "Assign berth"

Secondary actions:
- "Track vessel"
- "View history"
- "Create note"

States:
- On schedule
- Delayed
- Waiting
- Docked
- Departed
- Data unavailable

---

## 3. Berth Conflict Alert

Purpose:
Help operators understand and resolve a predicted berth conflict.

Required elements:
- Alert severity
- Affected berth
- Affected vessels
- Predicted conflict time
- Cause
- Recommended action
- Confidence level
- Acknowledge action
- Assign owner action

Primary action:
- "Review options"

Secondary actions:
- "Acknowledge"
- "Assign owner"
- "Dismiss with reason"

States:
- New
- Acknowledged
- Assigned
- Resolved
- Escalated

---

## 4. Simulation Mode

Purpose:
Allow users to test operational scenarios.

Required elements:
- Simulation banner
- Scenario name
- Changed variables
- Predicted impact
- Comparison to live state
- Reset simulation action
- Save scenario action

Primary action:
- "Run simulation"

Secondary actions:
- "Reset"
- "Save scenario"
- "Compare with live"

Rules:
- Simulation mode must be visually distinct.
- Simulated values must be labeled.
- Live operational controls should be protected from accidental changes.

---

# Interaction Rules

## Status visibility

Always show:
- Whether data is live, predicted, simulated, stale, or offline
- When data was last updated
- Whether an action succeeded, failed, or is still pending

## Alerts

Critical alerts must:
- Be visible in the overview
- Include severity and affected asset
- Include recommended next action
- Be accessible without relying only on red color
- Be dismissible only with confirmation or reason

## Map interactions

Users should be able to:
- Select vessels, berths, cranes, and zones
- Search for a vessel or asset
- Toggle layers
- Zoom and pan
- Reset the map view
- Open object details in the inspector panel

Map controls must:
- Have accessible labels
- Be keyboard reachable
- Preserve context when panels open or close

## Data confidence

Use labels:
- Live
- Predicted
- Simulated
- Stale
- Offline

Do not mix live and simulated data without clear labeling.

---

# Accessibility and Safety Notes

This is an operational interface. Accessibility issues may become safety issues.

Design must support:
- High contrast
- Keyboard navigation
- Screen reader labels
- Reduced motion
- Clear alert hierarchy
- Non-color status indicators
- Large displays and tablet use
- Fast scanning under pressure

Avoid:
- Tiny map controls
- Color-only alerts
- Dense unlabeled icons
- Flashing warnings
- Ambiguous timestamps
- Hidden critical actions

---

# Usability Heuristic Review

When reviewing screens, check:

1. **Visibility of system status**
   - Is data freshness visible?
   - Are loading, stale, and offline states clear?

2. **Match with the real world**
   - Does the UI use harbor operations language correctly?

3. **User control and freedom**
   - Can users exit simulation mode, undo filters, and close panels?

4. **Consistency and standards**
   - Are status chips, alerts, and map symbols consistent?

5. **Error prevention**
   - Are risky actions confirmed?
   - Are simulated changes protected from live operations?

6. **Recognition rather than recall**
   - Are vessel, berth, and alert details visible when needed?

7. **Flexibility and efficiency**
   - Can expert users search, filter, and jump quickly?

8. **Aesthetic and minimalist design**
   - Is the dashboard dense but not cluttered?

9. **Error recovery**
   - Are failed updates or stale data explained clearly?

10. **Help and documentation**
   - Are unfamiliar terms, confidence scores, and simulation results explained?

---

# Example AI Prompt Using This DESIGN.md

Use this prompt with Google Stitch, Figma Make, or another AI design tool:

```txt
Design a large-screen operational dashboard for HarborTwin, a digital twin for harbor operations.

Create the Live Harbor Overview screen.

The screen should include:
- A global header with product name, harbor local time, live data status, search, and user role.
- A left navigation rail.
- A large harbor map showing vessels, berths, restricted zones, and route lines.
- A right inspector panel for a selected delayed vessel.
- Metric cards for berth occupancy, waiting vessels, active alerts, crane availability, and wind speed.
- A bottom timeline showing past, current, predicted, and simulated events.
- At least one critical alert about a predicted berth conflict.

Use the DESIGN.md rules and tokens.
Make the design calm, precise, accessible, and suitable for a control-room display.
Clearly distinguish live, predicted, and simulated data.
Do not rely on color alone for operational status.