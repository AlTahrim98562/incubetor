# Environmental Monitoring & Control System Design Guidelines

## Design Approach
**Reference-Based**: Inspired by Nest Thermostat web interface and industrial control dashboards. Focus on clear environmental data visualization, intuitive controls, and real-time status indicators. This is a utility-first application where data clarity and control accessibility are paramount.

## Core Design Principles
1. **Data Primacy**: Temperature and humidity readings should be immediately visible and prominent
2. **Control Clarity**: Master switches and threshold controls must be obvious and easy to manipulate
3. **Status Transparency**: Current device states (bulb/mist maker on/off) clearly communicated through visual indicators
4. **Safety First**: Warning states for out-of-range conditions immediately apparent

## Typography System
- **Primary Font**: Roboto (via Google Fonts CDN)
- **Secondary Font**: Open Sans for body text
- **Hierarchy**:
  - Temperature/Humidity Displays: 48-64px bold (display values)
  - Section Headers: 24-32px semibold
  - Control Labels: 16-18px medium
  - Body/Status Text: 14-16px regular
  - Unit Labels (°C, °F, %): 18-24px light

## Layout System
**Dashboard Grid Layout** with responsive columns:
- Desktop: Two-column layout (Brooder | Incubator)
- Tablet: Two-column maintained
- Mobile: Single-column stack

**Spacing Primitives**: Use Tailwind units of 4, 5, 6, and 8 consistently (p-4, p-5, p-6, p-8, gap-4, gap-6, etc.). Primary container padding: p-6 to p-8. Card spacing: p-5 to p-6. Grid gaps: gap-4 to gap-6.

## Component Library

### 1. Environmental Display Cards
Large circular or rounded rectangular gauges showing:
- Current temperature (large, bold numerals)
- Current humidity (large, bold numerals)
- Unit toggles (°C/°F) integrated into display
- Gradient background fills indicating status (green=optimal, amber=warning, red=danger)

### 2. Threshold Control Panels
Dual-slider controls or numeric input fields:
- Min/Max temperature sliders (°C) with live preview
- Min/Max humidity sliders (%) with live preview
- Clear labels showing current threshold values
- Visual range indicators between min/max

### 3. Master Control Switches
Large toggle switches for each system:
- Brooder master switch (on/off with clear label)
- Incubator master switch (on/off with clear label)
- Disabled state when system is off (grayed controls)
- Prominent placement at top of each system card

### 4. Device Status Indicators
Icon-based status displays:
- Bulb status: Light bulb icon with on/off state (using Heroicons)
- Mist maker status: Droplet/water icon with on/off state
- Color-coded backgrounds: Green (active), Grey (inactive), Amber (warning)
- Small text labels beneath icons

### 5. Alert/Warning Banners
Contextual alerts for out-of-range conditions:
- Temperature too low/high
- Humidity too low/high
- System offline/disconnected
- Positioned at top of relevant system card

## Navigation & Header
Simple, functional header:
- App title: "Environmental Control System"
- Current timestamp/last update indicator
- Settings icon (if needed for future expansion)
- No heavy navigation required (single-page dashboard)

## Icons
**Heroicons via CDN** for all interface icons:
- Light bulb (outline/solid for bulb status)
- Beaker/droplet (for mist maker)
- Cog (settings)
- Exclamation triangle (warnings)
- Power (master switches)
- Thermometer, droplet icons for gauges

## Layout Structure

### Dashboard Organization (Desktop)
```
[Header: Title + Status]
[Two-Column Grid]
  [Brooder Card]              [Incubator Card]
    - Master Switch             - Master Switch
    - Temp/Humidity Display     - Temp/Humidity Display
    - Device Status Indicators  - Device Status Indicators
    - Threshold Controls        - Threshold Controls
    - Alerts (if any)           - Alerts (if any)
```

### Card Structure
Each system card contains (in vertical flow):
1. Master on/off switch (top, prominent)
2. Environmental display gauge (temperature + humidity side by side or stacked)
3. Device status row (bulb + mist maker indicators)
4. Threshold control section (temp min/max, humidity min/max)
5. Alert banner (conditional, appears when triggered)

## Real-time Data Visualization
- Smooth numerical transitions when values update
- Pulsing animation on active device indicators (subtle)
- Threshold range visualized as colored zones on gauges
- Update timestamp shown to confirm live connection

## Responsive Behavior
- Desktop (≥1024px): Side-by-side brooder/incubator cards
- Tablet (768-1023px): Side-by-side maintained, slightly compressed
- Mobile (<768px): Stacked single column, full-width cards

## Accessibility
- High contrast text on all backgrounds
- Toggle switches with ARIA labels
- Keyboard navigation for all controls
- Screen reader announcements for status changes
- Touch targets minimum 44x44px

## Images
No hero images required. This is a functional dashboard application. Use icon-based graphics and data visualization only.