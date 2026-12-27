title=Mubert
tags=ai, generative, audio, video
summary=One powerhouse for everything audio: music, voice, sound design, stems, cleanup and clearance, from the first idea to the final licensed file.
~~~~~~

[Website](https://mubert.com/) | Commercial 

## Usage

### MCP client
`claude mcp add --transport http mubert-music https://mcp.mubert.com/mcp`

### Skills
`npx skills add MubertAI/skills`

### AI Music API
`curl -X POST "https://music-api.mubert.com/api/v3/public/tracks" -H "customer-id: CUSTOMER_ID" -H "access-token: ACCESS_TOKEN" -d '{"duration": 60, "format": "wav"}'`

