# APEN — 24/7 voice reception agent

UML use case diagram and interface design for **APEN**, an AI voice agent that answers business calls 24/7: appointment booking, intent qualification, smart routing and callback summaries.

**Dossier réalisé par :** Chaimaa TAHIRI, Wissal SAAD, Fatine LOUDYI, Céline ALLALI, Lina SERGHINI, Luisa FELIX SALLES

**Page en ligne :** https://chaimaaatahiri1-123.github.io/apen-voice-agent/

## 1. UML use case diagram

![Use case diagram](use-case-diagram.svg)

- **Primary actors:** Caller (customer / patient), Business owner (receptionist / admin)
- **Secondary actors (external systems):** OpenAI Whisper, OpenAI GPT, Google Calendar API, SMTP email server, Vapi telephony
- Each caller use case `«include»`s the behaviour the system always runs for it (transcription, intent detection, calendar check, summary email, transfer).

## 2. Interface design — APEN Console

![Interface](images/interface.png)

Interactive version: [`interface.html`](interface.html) (the "Simulate a call" box detects an intent from the text you type).

## Files

| File | Content |
|---|---|
| `use-case-diagram.svg` | UML use case diagram (vector) |
| `images/use-case-diagram.png` | Same diagram as an image |
| `interface.html` | Interface design (HTML/CSS) |
| `images/interface.png` | Screenshot of the interface |
| `index.html` | Page that shows both |

Sample data in the interface is for illustration only.
