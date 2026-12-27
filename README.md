# Heat Alert Cotonou

An n8n workflow that checks the forecast for Cotonou, Benin, every morning at 7:00 and posts a heat alert on Discord when the day will feel dangerously hot.

![Workflow in n8n](docs/workflow.png)

## How it works

```mermaid
flowchart LR
    A[Schedule Trigger<br/>every day, 7:00] --> B[HTTP Request<br/>Open-Meteo API]
    B --> C{Max apparent<br/>temperature >= 36 °C?}
    C -- yes --> D[Gemini<br/>writes 3 safety tips]
    C -- no --> E[Stop]
    D --> F[Discord<br/>webhook message]
    B -. on failure .-> G[Error workflow<br/>Discord notification]
```

1. **Fetch:** gets the hourly and daily forecast (temperature, humidity, apparent temperature) from [Open-Meteo](https://open-meteo.com/), with no API key.
2. **Decide:** continues only if the maximum apparent temperature reaches 36 °C.
3. **Write:** Gemini writes three short tips in French for people who work outside, motorbike taxi drivers, children and older people.
4. **Send:** posts the peak temperature, the hours to avoid and the tips on Discord.

![Alert on Discord](docs/discord.png)

## Design choices

- **Apparent temperature, not air temperature.** Humidity makes a big difference in Cotonou. On 27 December 2026, a forecast of 31.7 °C felt like 37 °C.
- **Numbers never go through the LLM output.** The temperatures and hours in the message come straight from the API. Gemini only writes the tips, so it cannot get a figure wrong.
- **The alert does not depend on the LLM.** If Gemini fails after three tries, the message goes out with default tips.
- **A weather failure is reported.** Without a forecast there is nothing to send, so the run stops and a separate error workflow posts a notification.
- **No secrets in the repository.** The Gemini key and the Discord webhook URL are stored as n8n credentials.

## Run it

You need Docker, a free Gemini API key and a Discord webhook.

```bash
docker compose up -d
```

1. Open http://localhost:5678 and create the owner account.
2. Import both files from `workflows/`.
3. Add your Gemini and Discord credentials, and select them in the Gemini and Discord nodes.
4. In the settings of `Heat Alert Cotonou`, select `Heat Alert - Errors` as the error workflow.
5. Publish both workflows.

To use it for another city, change the latitude, longitude and time zone in the HTTP Request node, the time zone in `compose.yaml`, and the city name in the Gemini prompt and the Discord message.

## Limits

- The 36 °C threshold is a practical choice to avoid sending an alert every day. It is not a medical standard.
- The forecast describes the area around one point, not the differences between neighborhoods.
- n8n must be running at 7:00 for the alert to be sent.

## Stack

n8n, Docker Compose, Open-Meteo API, Gemini API, Discord webhooks