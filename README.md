# WhatsApp Bot Message Templates (Hebrew) 🇮🇱

A collection of **production-tested** WhatsApp Business API message templates in Hebrew for Israeli businesses. These templates have been refined across 50+ WhatsApp bot deployments.

## What's Inside

### Appointment Templates (`/appointment/`)
- `booking_confirmation.json` — Appointment confirmation with date, time, location
- `reminder_24h.json` — 24-hour advance reminder with confirm/reschedule buttons
- `reminder_2h.json` — 2-hour advance reminder
- `cancellation_confirmation.json` — Cancellation confirmation + waitlist offer
- `reschedule_options.json` — Available time slots for rescheduling

### Lead Collection Templates (`/leads/`)
- `welcome_message.json` — First-touch greeting with service menu
- `qualification_flow.json` — Step-by-step lead qualification (name, business, need, budget)
- `follow_up_24h.json` — 24-hour follow-up for unresponsive leads
- `follow_up_72h.json` — 72-hour follow-up (last chance)

### Customer Service Templates (`/support/`)
- `faq_menu.json` — Interactive FAQ menu with numbered options
- `hours_location.json` — Business hours and location info
- `price_list.json` — Dynamic price list template
- `human_handoff.json` — Smooth transition to human agent

### Marketing Templates (`/marketing/`)
- `promotion_announcement.json` — Time-limited promotion (compliant with Israeli spam law תיקון 40)
- `feedback_request.json` — Post-service feedback + Google review request
- `seasonal_greeting.json` — Holiday greetings (Rosh Hashana, Pesach, etc.)

## Usage

Each template includes:
- **Template text** in Hebrew (with RTL formatting notes)
- **Variables** marked with `{{1}}`, `{{2}}`, etc.
- **Button configurations** (Quick Reply / CTA)
- **Meta approval notes** — tips for getting templates approved faster

### Example: Booking Confirmation

```json
{
  "name": "booking_confirmation_he",
  "language": "he",
  "category": "UTILITY",
  "components": [
    {
      "type": "BODY",
      "text": "✅ התור שלך אושר!\n\n📋 {{1}}\n📅 {{2}}\n⏰ {{3}}\n📍 {{4}}\n\nצריך לשנות או לבטל? פשוט השב להודעה הזו.",
      "example": {
        "body_text": [["ייעוץ ראשוני", "יום ראשון, 15 במרץ 2026", "10:00-10:30", "רח' הרצל 123, אשדוד"]]
      }
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {"type": "QUICK_REPLY", "text": "אישור ✓"},
        {"type": "QUICK_REPLY", "text": "שינוי תור"},
        {"type": "QUICK_REPLY", "text": "ביטול"}
      ]
    }
  ]
}
```

## RTL Considerations

Hebrew WhatsApp templates require special attention:

1. **Mixed content** — When combining Hebrew and English (dates, names), test on both iOS and Android
2. **Emoji placement** — Put emojis at the START of RTL lines, not the end
3. **Number formatting** — Dates and prices display correctly in RTL context
4. **Line breaks** — Use `\n` generously; dense Hebrew text is hard to read on mobile

## Compliance Notes (Israel)

- **Anti-Spam Law (תיקון 40)**: Marketing messages require opt-in consent. These templates include consent verification patterns.
- **Privacy**: Templates are designed to minimize personal data in message bodies. Use variables for names/details.
- **Meta Approval**: All templates follow Meta's Business Messaging Policy guidelines for faster approval.

## Built With

These templates are designed to work with:
- **[n8n](https://n8n.io)** — Open-source workflow automation
- **[WAHA](https://waha.devlike.pro/)** — WhatsApp HTTP API (self-hosted)
- **WhatsApp Cloud API** — Meta's official cloud API
- Any WhatsApp Business API provider

## Real-World Results

From deployments using these templates:
- **40-60%** reduction in no-shows (appointment reminders)
- **30-50%** improvement in lead conversion (qualification flow)
- **3-5x** more Google reviews (feedback request template)
- **70%+** reduction in "where is my order?" calls (status updates)

## About

Created by **[Achiya Automation](https://achiya-automation.com)** — WhatsApp bot and business automation specialists based in Israel.

- 50+ WhatsApp bot projects delivered
- 5.0★ Google rating
- Specializing in Israeli market (Hebrew, compliance, local integrations)

### Useful Resources
- [WhatsApp Bot Complete Guide](https://achiya-automation.com/blog/whatsapp-bot-complete-guide/)
- [WhatsApp Business API Guide](https://achiya-automation.com/blog/whatsapp-business-api-guide/)
- [WhatsApp Bot Pricing Guide 2026](https://achiya-automation.com/blog/whatsapp-bot-pricing-guide-2026/)
- [n8n Complete Guide (Hebrew)](https://achiya-automation.com/blog/n8n-complete-guide-hebrew/)
- [Business Automation Guide](https://achiya-automation.com/blog/business-automation-complete-guide/)

## License

MIT — Use freely in your projects. Attribution appreciated but not required.

---

*If these templates save you time, consider giving the repo a ⭐ — it helps others find it!*
