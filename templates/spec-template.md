# [Project Name] — Specification

> Version: 1.0
> Author: [Your Name]
> Date: [Date]
> Status: Draft | Review | Final

---

## 1. Overview

What this software does and why it exists. (2-3 sentences max)

**Example:** "A single-page website for a barbershop that shows services, prices, location, and lets customers book appointments online. Built to replace the current Facebook-only presence and capture walk-in traffic searching Google."

---

## 2. Users

Who uses this? Be specific.

- **Primary user:** [Who they are, what they need, their skill level]
- **Secondary user:** [If applicable]
- **Environment:** [Desktop? Mobile? Both? What browser/device?]

**Example:**
- Primary: Barbershop customers in Queens, NY. Age 18-45. Browsing on iPhone. Non-technical.
- Secondary: Shop owner who needs to see bookings. Uses an iPad behind the counter.

---

## 3. What It Must Do (Functional Requirements)

Use "MUST" for required features. Be specific and testable.

- The system MUST [do specific thing]
- The system MUST [do another specific thing]
- When [condition], the system MUST [specific response]

**Example:**
- The system MUST display a hero section with the shop name, address, and phone number
- The system MUST show a services table with: service name, duration, and price
- When a user taps the phone number on mobile, the system MUST initiate a phone call
- The system MUST load in under 2 seconds on a 3G connection

---

## 4. What It Must NOT Do (Constraints)

- The system MUST NOT [bad behavior]
- The system MUST NOT require [unwanted dependency]
- The system MUST NOT exceed [limit]

**Example:**
- The system MUST NOT require user login to view services
- The system MUST NOT use any external CDN (all assets self-contained)
- The system MUST NOT store any personal data without user consent

---

## 5. User Flows

Step-by-step: what happens when a user does X?

### Flow 1: [Name of flow]
1. User [action]
2. System shows [what they see]
3. User [next action]
4. System responds with [result]

**Example:**
### Flow 1: Book an Appointment
1. User taps "Book Now" button
2. System shows calendar with available time slots
3. User selects Wednesday, March 5 at 2:00 PM
4. System shows form: Name, Phone, Service dropdown
5. User fills in details and taps "Confirm"
6. System shows "Booked! You'll get a text reminder."
7. System sends booking data to Supabase

---

## 6. Edge Cases

What happens when things go wrong? Think about every "what if."

- If [bad thing happens]: [what the system does]
- If [unusual input]: [how the system handles it]

**Example:**
- If no time slots are available: Show "Fully booked today! Call us at (555) 123-4567"
- If the user enters letters in the phone field: Show inline error "Please enter a valid phone number"
- If Supabase is unreachable: Store booking locally and retry when connection returns
- If user double-taps "Confirm": Only submit once (disable button after first tap)

---

## 7. Look & Feel

- Layout: [Mobile-first? Max width? Grid?]
- Colors: [Background, text, accent — use hex codes]
- Typography: [Font family, sizes]
- Branding: [Logo, images, style]

**Example:**
- Mobile-first, single column, max-width 640px
- Background: #0d1117 (dark), Text: #e6edf3, Accent: #58a6ff
- Font: Inter from Google Fonts, body 16px, headings bold
- Logo: Use existing logo at /assets/logo.png

---

## 8. Technical Constraints (Optional)

Only include if you have specific technical requirements.

- Stack: [What to build with, if you care]
- Hosting: [Where it will live]
- APIs: [What external services it connects to]
- Performance: [Specific targets]

**Example:**
- Static HTML/CSS/JS (no framework needed for a simple site)
- Host on Vercel (free tier)
- Connects to: Supabase (database), Twilio (SMS reminders)
- Lighthouse score must be 90+ on mobile

---

## 9. Definition of Done

How do we know it's finished? Binary yes/no checklist.

- [ ] [Specific, testable criterion]
- [ ] [Another criterion]
- [ ] [Performance target]
- [ ] [Device/browser test]

**Example:**
- [ ] All services display with correct names, durations, and prices
- [ ] Booking form submits to Supabase and stores correctly
- [ ] Phone number is click-to-call on mobile
- [ ] Page loads under 2 seconds on 3G (test with Chrome DevTools)
- [ ] No horizontal scroll on iPhone SE (375px wide)
- [ ] Works in Safari, Chrome, and Firefox
- [ ] All text is readable (contrast ratio 4.5:1 minimum)

---

## Changelog

| Date | Version | Changes |
|------|---------|---------|
| [Date] | 1.0 | Initial spec |
