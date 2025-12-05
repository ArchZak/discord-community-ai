# DISCORD BOT AND CSC INFRA

Hello, just wanted to dump my thoughts and ideas somewhere about how what discord bot functions should exist and how to implement:

## DATA GATHERING

I think there should be some sort of center data drawer type thing where we can have AI agents access(MCP...)
ChromaDB would be goated, it is a vector database and probably one of the fastest implementations out there right now
It can run locally or as a server, but the important thing is its tree implemenation which lets really fast similarity searches fire off
Would be very good for modularity, instead of hardcoding everything into the bot, we can have it centralized and then use it for other
stuff like the CSC website

Discord conversations from questions forums can be extracted and put into unstructured database like mongodb

A visualization to promote idea of central db:

!ask (question) msg sent in discord -> discord AI agent reads question -> discord AI checks chromadb -> AI returns best answer

## TLDR

Bot write in TypeScript, MongoDB
Bot gets !ask message -> bot hands msg to AI agent -> AI agent checks Chromadb for answers -> AI agent returns answer -> Bot posts answer
Bot scrapes channels in questions forums -> posts it inside mongodb collection


MCP + ChromaDB server written in Python

AI agent with MCP to access chromadb
AI judge model to check conversations and add "facts" to chroma (could also just shove the whole convo inside chroma... idk how much it matters)
