# The Obsidian Dashboard Suite - Navigation Guide

## Overview
The Obsidian is a unified attendance and analytics dashboard system. All components are now fully connected through a centralized navigation system.

## Navigation Structure

### Main Hub (Entry Point)
- **File:** `/index.html`
- **Purpose:** Central dashboard hub with quick access to all modules
- **Features:**
  - Dashboard overview with system status metrics
  - Quick access cards for each module
  - Navigation to all sub-modules
  - Responsive design with mobile support

### Core Modules

#### 1. Dashboard Home
- **Desktop:** `dashboard_home/code.html`
- **Responsive:** `dashboard_home_responsive/code.html`
- **Purpose:** Main dashboard with key metrics and overview
- **Navigation Items:**
  - Dashboard (Active): Home
  - Attendance Log: View attendance records
  - Users: User management
  - Analytics: Analytics dashboard
  - Admin: Admin review panel

#### 2. Attendance Log
- **Desktop:** `attendance_log/code.html`
- **Responsive:** `attendance_log_responsive/code.html`
- **Purpose:** Manage and track attendance records with detailed logs
- **Navigation Items:**
  - Dashboard: Back to main dashboard
  - Attendance Log (Active): Current page
  - Users: User management
  - Analytics: Analytics dashboard
  - Admin: Admin review panel

#### 3. Users Management
- **Desktop:** `users_management/code.html`
- **Responsive:** `users_management_responsive/code.html`
- **Purpose:** Manage user accounts, roles, and permissions
- **Navigation Items:**
  - Dashboard: Back to main dashboard
  - Attendance Log: View attendance records
  - Users (Active): Current page
  - Analytics: Analytics dashboard
  - Admin: Admin review panel

#### 4. Analytics Dashboard
- **Desktop:** `analytics_dashboard/code.html`
- **Responsive:** `analytics_dashboard_responsive/code.html`
- **Purpose:** Advanced analytics with visualizations and trend analysis
- **Navigation Items:**
  - Dashboard: Back to main dashboard
  - Attendance Log: View attendance records
  - Users: User management
  - Analytics (Active): Current page
  - Admin: Admin review panel

#### 5. Admin Review Panel
- **Desktop:** `admin_review_panel/code.html`
- **Responsive:** `admin_review_panel_responsive/code.html`
- **Purpose:** Administrative controls and system-wide review
- **Navigation Items:**
  - Dashboard: Back to main dashboard
  - Admin Review (Active): Current page
  - Attendance Log: View attendance records
  - Users: User management
  - Analytics: Analytics dashboard

#### 6. Architecture Admin
- **File:** `the_obsidian_architecture_admin/code.html`
- **Purpose:** System architecture and infrastructure administration
- **Navigation Items:**
  - Architecture (Active): Current page
  - Dashboard: Back to main dashboard
  - Attendance Log: View attendance records
  - Users: User management
  - Analytics: Analytics dashboard

## Navigation Implementation

### Desktop Layout
- Fixed sidebar navigation (64px width on desktop, hidden on mobile)
- Navigation drawer with logo and navigation menu
- Active state indicators for current page
- Smooth transitions and hover effects

### Mobile/Responsive Layout
- Collapsible sidebar with hamburger menu
- Mobile overlay to close sidebar
- Touch-friendly navigation items
- Full-screen overlay on mobile when sidebar is open

### Design System
All modules follow **The Obsidian** design system:
- Color Scheme: Midnight blues and accent colors
- Typography: Inter font family
- Components: Glass morphism, rounded corners, smooth transitions
- Dark mode: Full dark theme implementation

## File Structure
```
saas_attendance_dashboard/
├── index.html                              (Main hub)
├── dashboard_home/
│   └── code.html                          (Desktop version)
├── dashboard_home_responsive/
│   └── code.html                          (Responsive version)
├── attendance_log/
│   └── code.html                          (Desktop version)
├── attendance_log_responsive/
│   └── code.html                          (Responsive version)
├── users_management/
│   └── code.html                          (Desktop version)
├── users_management_responsive/
│   └── code.html                          (Responsive version)
├── analytics_dashboard/
│   └── code.html                          (Desktop version)
├── analytics_dashboard_responsive/
│   └── code.html                          (Responsive version)
├── admin_review_panel/
│   └── code.html                          (Desktop version)
├── admin_review_panel_responsive/
│   └── code.html                          (Responsive version)
├── the_obsidian_architecture_admin/
│   └── code.html                          (System architecture)
├── obsidian_flux/
│   └── DESIGN.md                          (Design specifications)
└── NAVIGATION.md                          (This file)
```

## How to Use

1. **Start at the Hub:**
   - Open `index.html` in your browser
   - This is the main entry point

2. **Navigate Between Modules:**
   - Use the sidebar navigation menu
   - Click any module card to navigate
   - Click your current location to stay on the same page

3. **Mobile Navigation:**
   - Tap the hamburger menu icon (☰) to open sidebar
   - Tap the close (×) icon or the overlay to close sidebar
   - Tap any navigation item to navigate

4. **Active States:**
   - Current page is highlighted in blue (#05183c background)
   - Other pages have hover effects
   - Clear visual indication of location in the app

## Navigation Links

### Relative Path Links
All links use relative paths for cross-module navigation:
- `./code.html` - Same module
- `../module_name/code.html` - Different module

### Example Navigation Pattern
```html
<!-- From attendance_log/code.html -->
<a href="../dashboard_home/code.html">Dashboard</a>
<a href="./code.html">Attendance (Current)</a>
<a href="../users_management/code.html">Users</a>
```

## Color Scheme

### Primary Colors
- **Surface:** #060e20 (Background)
- **Surface Container:** #05183c (Active states, highlighted)
- **Surface Container Low:** #06122d (Hover states)
- **Primary:** #c4c7c9 (Text, accents)
- **Tertiary:** #9093ff (Highlights, CTAs)

### Text Colors
- **On Surface:** #dee5ff (Primary text)
- **On Surface Variant:** #91aaeb (Secondary text)

## Responsive Breakpoints

- **Mobile:** < 768px (md breakpoint)
- **Tablet:** 768px - 1024px
- **Desktop:** > 1024px

The navigation automatically adapts:
- Mobile: Sidebar hidden, hamburger menu visible
- Desktop: Sidebar always visible, hamburger menu hidden

## Future Enhancements

Potential additions to the navigation system:
1. Search functionality across modules
2. Quick access shortcuts
3. Breadcrumb navigation
4. User profile menu
5. Settings module
6. Help/Documentation links
7. Notification center
8. Dark/Light theme toggle

---

**Last Updated:** April 2026
**Design System:** The Obsidian Layer
**Version:** 1.0
