# Women's Health Hospital Chatbot

A no-code Telegram chatbot that registers patients, books appointments
against a live calendar, sends reminders, and escalates urgent cases.
Demo project using fictional data. Not medical advice.

## Demo
Shown through screenshots and a demo video. It is not running as a
public service. All data shown is fictional.

## Features
- Safe general women's health answers (no diagnosis, no medication advice)
- Registers new patients and recognises returning ones
- Remembers conversation context
- Books, reschedules and cancels appointments after checking availability
- Escalates urgent concerns to staff as calendar alerts
- Daily Telegram reminders

## Architecture
Telegram Bot → Make.com → Google Gemini → Airtable + Google Calendar

## Lessons learned
- Prompt rules matter more than model choice
- Free-tier API limits can switch off an instant-trigger scenario
- Test with messy, realistic chats
