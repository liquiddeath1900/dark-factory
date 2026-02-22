# [Project Name] — Scenario Suite

> Version: 1.0
> Author: [Your Name]
> Date: [Date]
> Spec Reference: [Link to the spec this tests]

---

## About This File

Scenarios describe what the software should DO from a user's perspective.
They live OUTSIDE the codebase — AI agents never see these during development.
They are our "holdout set" — the honest test of whether the AI built it right.

**Format:** Given-When-Then (Gherkin)
- **Given:** The starting condition (what's already true)
- **When:** The user action (what they do)
- **Then:** The expected result (what should happen)

---

## Happy Path Scenarios

These test the main flows — everything goes right.

### Scenario 1: [Name — describe the user journey]

```gherkin
Given [starting condition]
  And [additional context if needed]
When [user does something]
  And [optional: additional action]
Then [expected visible result]
  And [optional: additional expected result]
  And [optional: data/system expectation]
```

**Example:**
### Scenario 1: Customer books a haircut

```gherkin
Given a customer visits the barbershop website on an iPhone
  And it is a Tuesday at 10:00 AM
When they tap "Book Now"
  And they select "Wednesday, March 5 at 2:00 PM"
  And they enter Name="Mike", Phone="555-9876", Service="Haircut"
  And they tap "Confirm"
Then they see "Booked! You'll get a text reminder."
  And the Supabase bookings table contains a new row with their info
  And the booking status is "confirmed"
```

### Scenario 2: [Name]

```gherkin
Given [condition]
When [action]
Then [result]
```

### Scenario 3: [Name]

```gherkin
Given [condition]
When [action]
Then [result]
```

---

## Edge Case Scenarios

These test what happens when things go WRONG. Write at least 4.

### Scenario E1: [What goes wrong]

```gherkin
Given [condition that sets up the failure]
When [user action that triggers it]
Then [how the system handles it gracefully]
  And [what the user sees — NOT an error page]
```

**Example:**
### Scenario E1: No available time slots

```gherkin
Given all time slots for the next 7 days are booked
When a customer taps "Book Now"
Then they see "We're fully booked this week! Call us at (555) 123-4567 to get on the waitlist."
  And the phone number is click-to-call on mobile
```

### Scenario E2: [What goes wrong]

```gherkin
Given [failure condition]
When [action]
Then [graceful handling]
```

### Scenario E3: Network/API failure

```gherkin
Given [external service] is unreachable
When the user [action that depends on that service]
Then [fallback behavior — never a blank screen or cryptic error]
```

### Scenario E4: Invalid user input

```gherkin
Given a user is filling out [form/input]
When they enter [invalid data — specify exactly what]
Then they see [specific, helpful error message]
  And the form does NOT submit
  And their other valid entries are preserved
```

---

## Performance Scenarios

### Scenario P1: Page load speed

```gherkin
Given a user on a 3G mobile connection
When they navigate to the main page
Then the page is fully interactive within 3 seconds
  And no layout shift occurs after initial render
```

### Scenario P2: Concurrent users

```gherkin
Given 50 users are accessing the system simultaneously
When they all submit forms at the same time
Then all submissions are recorded correctly
  And no user sees an error
```

---

## Accessibility Scenarios

### Scenario A1: Screen reader

```gherkin
Given a user navigating with VoiceOver on iPhone
When they move through the page
Then all interactive elements are announced with labels
  And the form can be completed entirely by voice
```

### Scenario A2: Keyboard navigation

```gherkin
Given a user navigating with keyboard only (no mouse)
When they tab through the page
Then focus moves in logical order
  And all buttons and links are reachable
```

---

## Checklist Before Running Scenarios

- [ ] Scenarios are stored in a SEPARATE directory from the codebase
- [ ] AI agents do NOT have access to this file during development
- [ ] Each scenario tests observable USER behavior (not internal code)
- [ ] Happy paths AND failure paths are covered
- [ ] Scenarios are specific enough to be pass/fail (not "it looks nice")
- [ ] At least 5 scenarios per major feature

---

## Results Log

| Run Date | Scenarios Passed | Scenarios Failed | Notes |
|----------|-----------------|------------------|-------|
| | /  | | |
