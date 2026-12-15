# Holiday Countdown Announcement

Have Home Assistant count down to a holiday or custom all-day calendar event on your speaker. On the event day, it plays a greeting. You control when it speaks with a toggle helper, so you can include the announcement in a morning routine or trigger it from a dashboard.

![Holiday Countdown Announcement blueprint in Home Assistant](blueprint_demo.png)

## Set up a countdown

Import [holiday_countdown.yaml](holiday_countdown.yaml) as a Home Assistant automation blueprint. Create one automation per countdown.

1. Choose your **Calendar** (default `calendar.holidays`) and **Holiday or custom event title**. The dropdown includes 18 titles from the 2027 Wisconsin holiday calendar. For other events, enter the exact calendar title, including capitalization.
2. Set **Days before the event to start** to a value from 0 to 364. The default is 25. Choose 0 to hear only the event-day greeting.
3. Select a toggle helper (`input_boolean`) as the **Announcement trigger**. Create one first if needed.
4. Choose a **Text-to-speech engine** and a **Speaker** that can play its audio.
5. Customize the two messages, choose whether to repeat the countdown, and save the automation.

The calendar supplies the dates each time the automation runs. If one entry lists multiple holidays separated by a semicolon and a space, you can select either title individually. For example, **Christmas Eve** matches `Christmas Day (observed); Christmas Eve`.

The blueprint uses Home Assistant’s `tts.speak` action for every compatible media player. It sends the message even when the speaker is idle. During playback, the speaker’s integration determines whether the message plays over the current audio or interrupts it.

## Trigger an announcement

Each time the helper switches from **off** to **on**, the automation looks for the nearest matching all-day event from today through the end of the countdown window. It stays silent outside that window and skips past dates.

For a daily announcement, have your morning routine turn the helper on and then back off. The blueprint leaves the helper on until you or another automation turns it off. Switching it on again can play another announcement the same day.

With the default 25-day countdown for **Christmas Day**, here's what you hear when you trigger it.

| Date | Announcement |
| --- | --- |
| November 29 | Silent |
| November 30 | Only 25 days until Christmas Day! |
| December 24 | Only 1 day until Christmas Day! |
| December 25 | Today is Christmas Day! |
| December 26 | Silent |

## Repeat the countdown when this event returns

- **On (default)** — Use for annual holidays. The automation stays enabled and announces again when triggered during the next countdown.
- **Off** — Use for a one-time event, such as a wedding or vacation. The automation disables itself after the event-day greeting action succeeds.

If the greeting never runs or the speech action fails, the one-time automation stays enabled. **Run actions** performs a live calendar check and can play the greeting and disable a one-time automation on the event day.

## Customize the messages

| Message | Default text |
| --- | --- |
| Countdown message | `Only {numDays} {unit} until {holiday}!` |
| Event day message | `Today is {holiday}!` |

Use `{numDays}` for the number of days left, `{unit}` for “day” or “days”, and `{holiday}` for the selected title. Both messages support all three placeholders. Existing messages using `{days}` also work.