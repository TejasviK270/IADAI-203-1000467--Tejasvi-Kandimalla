# IADAI-203-1000467--Tejasvi-Kandimalla

# MindPatch: AI-Assisted Digital Detox and Wellness Planner

## Overview
MindPatch is a prototype for students facing screen fatigue and academic stress. It helps them notice how mood and screen use interact and suggests small breaks that fit their day.

**Prototype:** https://gazelle-qr6xqg.my.canva.site/

**Wireframes:** https://www.figma.com/design/dFb11BSSEJ58SEOg9y6rSg/Untitled?node-id=0-1&t=cSHjAGqKsljS8OuK-1

## Problem Statement
Students need a gentle, private way to notice how screen use and mood interact, and to take small breaks that fit their schedule.

## Research Findings
- A 3-week limit of 2 hours of smartphone use a day gave small to medium improvements in students' depressive symptoms, stress, sleep and well-being. Use rose again afterwards (Pieh et al., 2025).
- Problematic social media use among surveyed adolescents rose from 7% in 2018 to 11% in 2022 (WHO Europe, 2024).
- Evidence on technology and well-being is mixed and the link can run both ways, so MindPatch promotes balance rather than bans (WHO Europe, 2025).
- Headspace, Forest and Reflectly informed the breathing breaks, visual rewards and journal prompts.

## Features
1. **Mood Logger:** labelled emoji slider and colours
2. **Screen-Time Dashboard:** manual input, with sync as a future feature
3. **AI Detox Planner:** rule-based break suggestions with a reason
4. **Gratitude Journal:** three good things
5. **Habit Tracker:** goals, streaks and leaf badges
6. **Wellness Tips:** daily tips and simulated nudges

## App Flow and Navigation
Home → Mood → Screen Time → Plan → Break → Habits

A bottom bar gives access to Home, Mood, Plan, Journal and Habits. Screen Time and Wellness Tips also open from Home.

## AI Logic
The AI is simulated with rules. No model is trained.

| Mood (1-5) | Screen time | Suggestion |
|---|---|---|
| 1-2 | Over 120 min | 20-min walk (wind-down after 21:00) |
| 1-2 | 120 min or less | 5-min breathing break |
| 3-5 | Over 240 min | 30-min offline block |
| 3-5 | 121-240 min | 10-min stretch |
| 3-5 | 120 min or less | Gratitude prompt |

If the user is busy, the reminder waits until the busy period ends. After 5 days, the design adapts reminder time and break length. This is simulated in the behaviour log.

## Screenshots
![Home](screenshots/01_home.png)
![Mood](screenshots/02_mood.png)
![Screen time](screenshots/03_screentime.png)
![Planner](screenshots/04_planner.png)
![Journal](screenshots/05_journal.png)
![Habits](screenshots/06_habits.png)
![Tips](screenshots/07_tips.png)

### Pseudocode

```
INPUT mood, screen_minutes, current_time, busy_from, busy_until

IF mood <= 2 AND screen_minutes > 120:
    plan = "20-min walk"
ELSE IF mood <= 2:
    plan = "5-min breathing"
ELSE IF screen_minutes > 240:
    plan = "30-min offline block"
ELSE IF screen_minutes > 120:
    plan = "10-min stretch"
ELSE:
    plan = "gratitude prompt"

IF plan = "20-min walk" AND current_time >= 21:00:
    plan = "20-min wind-down"

IF busy_from <= current_time < busy_until:
    remind_at = busy_until
ELSE:
    remind_at = current_time

SAVE mood, screen_minutes, current_time, plan, completed

AFTER 5 days of logs:
    reminder_time = most common logging hour - 15 minutes
    IF average mood <= 2.5:
        shorten breaks and suggest talking to someone trusted
    IF one break type skipped 3 times:
        offer a different break
```

- [Flowchart](ai_flowchart.png)
- [Behaviour log](Simulated%20behaviour%20log.csv)

## Ethics and Accessibility
Mood and journal data are sensitive, so a real version needs consent, minimal storage, encryption and deletion. Users can skip suggestions. The design uses text labels, readable contrast and large buttons. It is not medical advice, and very low mood points users to human support.

## Intended Impact
Greater self-awareness, more regular breaks and calmer daily routines. These effects have not been measured in this prototype.

## Future Work
User testing with students, real screen-time sync, calendar and wearable integration, and opt-in sentiment analysis.

## Tools
Figma, Canva Code, draw.io, Google Sheets, GitHub

## References
- Lally, P. et al. (2010). How are habits formed: Modelling habit formation in the real world. *European Journal of Social Psychology*, 40(6), 998-1009.
- Pieh, C. et al. (2025). Smartphone screen time reduction improves mental health: a randomized controlled trial. *BMC Medicine*, 23, 107. https://doi.org/10.1186/s12916-025-03944-z
- Thaler, R. H. and Sunstein, C. R. (2008). *Nudge*. Yale University Press.
- WHO Regional Office for Europe (2024). Teens, screens and mental health. https://www.who.int/europe/news-room/25-09-2024-teens--screens-and-mental-health
- WHO Regional Office for Europe (2025). Addressing the digital determinants of youth mental health and well-being: policy brief. https://www.who.int/europe/publications/i/item/WHO-EURO-2025-12187-51959-79685
