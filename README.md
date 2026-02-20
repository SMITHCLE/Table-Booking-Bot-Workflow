# Table Booking Bot

**Conversational AI agent that books restaurant tables in real-time.**

## What It Does

Customers chat naturally with an AI to book a table — no forms, no friction. Bot extracts details, checks availability, and confirms the booking instantly.

## Business Impact

- **24/7 bookings** — Customers book anytime without calling
- **Zero overbooking** — AI checks availability before confirming
- **Instant confirmation** — Real-time reservations in Google Sheets

## How It Works

1. Customer describes booking (name, date, time, party size)
2. AI extracts details from natural language
3. Bot checks existing bookings for conflicts
4. If available → Adds booking instantly
5. If booked → Suggests alternative times

## Technical Stack

**Architecture:** Conversational AI with memory and tool integration  
**Stack:** LangChain + Google Gemini | n8n orchestration | Google Sheets API | Chat interface

**Key Features:**
- Natural language understanding
- Conflict detection (prevents double-booking)
- Conversational memory (multi-turn context)
- Real-time Google Sheets integration
- Graceful error handling

## Example

**Customer:** "Can I book a table for 4 on Friday at 7pm under Smith?"  
**Bot:** Checks availability → *"Perfect! I've booked you for 4 people, Friday 7pm. See you then!"*

**Customer:** "What about Saturday at 7?"  
**Bot:** Checks availability → *"That slot is taken. How about 8pm instead?"*

## Setup

1. Deploy to n8n
2. Connect Google Gemini API + Google Sheets
3. Share booking sheet with customers
4. Live

---

**Demonstrates:** Conversational AI • LLM integration • Tool use & function calling • State management • Real-time API orchestration • Conflict resolution logic
