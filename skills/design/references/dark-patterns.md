# Dark Patterns Reference

Dark patterns are deceptive UI/UX patterns designed to trick users into doing things they didn't intend. This reference provides comprehensive examples to avoid.

## Categories of Dark Patterns

### 1. Misdirection

Directing user attention away from important information.

**Examples:**

- Highlighting "Accept" while making "Decline" nearly invisible
- Placing important warnings in tiny, low-contrast text
- Using visual design to draw eyes away from opt-outs
- Burying important information in lengthy text

**Humane Alternative:**

- Give equal visual weight to all options
- Make important information prominent
- Use clear visual hierarchy that aids decision-making

---

### 2. Disguised Ads

Making advertisements look like content or navigation.

**Examples:**

- Ads styled as article recommendations
- Download buttons that are actually ads
- Native ads without clear "Sponsored" labels
- Fake system notifications that are ads

**Humane Alternative:**

- Clearly label all sponsored content
- Use distinct visual styling for ads
- Never mimic system UI for promotional content

---

### 3. Forced Continuity

Making it easy to sign up but difficult to cancel.

**Examples:**

- Requiring phone calls to cancel online subscriptions
- Hiding cancellation options deep in settings
- Auto-renewing without clear notice
- Requiring multiple confirmation steps to cancel

**Humane Alternative:**

- Make cancellation as easy as signup
- Send clear renewal reminders before charging
- Provide prominent unsubscribe links

---

### 4. Roach Motel

Easy to get into, hard to get out of.

**Examples:**

- One-click account creation, multi-step deletion
- Easy data import, no data export
- Simple privacy erosion, complex privacy restoration
- Quick feature enablement, hidden feature disablement

**Humane Alternative:**

- Match the difficulty of entry and exit
- Provide complete data portability
- Make all settings equally accessible

---

### 5. Privacy Zuckering

Confusing users into sharing more than intended.

**Examples:**

- Complex, frequently-changing privacy settings
- Default-public sharing with hidden options
- Confusing language about data usage
- Bundled permissions that require accepting all

**Humane Alternative:**

- Default to private/minimal sharing
- Use plain language for privacy controls
- Offer granular, unbundled permissions

---

### 6. Confirm Shaming

Using guilt or shame to steer user decisions.

**Examples:**

- "No thanks, I don't want to save money"
- "I'll miss out on great deals"
- "No, I don't care about my health"
- Using sad imagery for decline options

**Humane Alternative:**

- Use neutral language for all options
- Respect user choices without judgment
- Present options as equally valid

---

### 7. Bait and Switch

Advertising one thing but delivering another.

**Examples:**

- Free trials that auto-convert to paid
- "Free" apps with required in-app purchases
- Features removed after purchase
- Terms that change after signup

**Humane Alternative:**

- Be explicit about what users will get
- Clearly communicate trial conversions
- Maintain advertised features

---

### 8. Hidden Costs

Revealing additional costs late in the process.

**Examples:**

- Service fees added at checkout
- Mandatory tips presented as optional
- Shipping costs hidden until final step
- Subscription costs buried in fine print

**Humane Alternative:**

- Show all costs upfront
- Include fees in advertised prices
- Clearly disclose pricing structure early

---

### 9. Trick Questions

Confusing wording that leads to unintended choices.

**Examples:**

- Double negatives in opt-out checkboxes
- Inconsistent checkbox meaning (check to opt out vs in)
- Confusing "yes/no" question phrasing
- Legal jargon obscuring actual meaning

**Humane Alternative:**

- Use clear, consistent language
- Make checkbox meanings obvious
- Avoid double negatives

---

### 10. Friend Spam

Using contact access to spam user's contacts.

**Examples:**

- Sending invites "on behalf of" users
- Accessing contacts without clear consent
- Repeated prompts to invite contacts
- Making contact import seem required

**Humane Alternative:**

- Never access contacts without explicit consent
- Never send messages users haven't approved
- Make contact features optional

---

### 11. Infinite Scroll / Bottomless Bowls

Eliminating natural stopping points.

**Examples:**

- Endless content feeds with no end marker
- Auto-loading next episodes
- Continuous content streams
- Removing pagination entirely

**Humane Alternative:**

- Include "all caught up" indicators
- Use pagination or "load more" buttons
- Provide natural content boundaries

---

### 12. Urgency & Scarcity

Creating false or exaggerated urgency.

**Examples:**

- "Only 2 left!" (when restocked constantly)
- Countdown timers that reset
- "Limited time" offers that never end
- Fake "others viewing this" counters

**Humane Alternative:**

- Only show genuine scarcity/urgency
- Let products speak for themselves
- Avoid manufactured pressure

---

### 13. Nagging

Repeatedly requesting the same action.

**Examples:**

- Constant app rating requests
- Repeated subscription upgrade prompts
- Persistent cookie consent re-asking
- Recurring permission requests

**Humane Alternative:**

- Respect user decisions
- Limit repeated requests
- Remember dismissed prompts

---

## Detection Checklist

When reviewing designs, watch for:

- [ ] Are decline options less visible than accept options?
- [ ] Is important information hidden or de-emphasized?
- [ ] Are there any double negatives or confusing language?
- [ ] Is cancellation harder than signup?
- [ ] Are there hidden costs revealed late?
- [ ] Does the design use shame or guilt?
- [ ] Are there manufactured urgency elements?
- [ ] Does the flow push users toward one option?
- [ ] Are privacy defaults set to maximum sharing?
- [ ] Is there resistance to user-chosen exits?
