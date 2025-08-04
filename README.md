# Dad Joke Generator & Delivery Coach 🎭

The ultimate digital haven for groan-inducing puns and cringe-worthy comedy gold. This project combines AI-powered joke generation with personalized delivery coaching to create the perfect dad joke experience.

## What is this?

An AI-powered application that:
- **Generates endless dad jokes** from various categories like "Punny Business" and "So Bad, It's Good"
- **Coaches your delivery** with feedback on timing, cringe factor, and convincing sincerity
- **Builds a community** through joke ratings and rankings
- **Embraces retro aesthetics** with 8-bit graphics and cheesy sound effects

## Core Features

### 🎲 Joke Generation Engine
Select from themed categories and receive an endless stream of AI-generated dad jokes guaranteed to elicit groans of laughter (or horror).

### 📚 Category Selection
Browse joke categories tailored to your specific cringe needs:
- Punny Business
- Anti-Joke Jamboree
- Animal Antics
- Knock-Knock Chaos

### 🎯 Delivery Coach
Input your joke delivery and receive personalized feedback on your performance. Perfect your timing and master the art of feigning sincerity.

### ⭐ Community Ratings
Rate jokes and contribute to community-driven rankings. Let the cringe-off begin!

## Tech Stack

- **Frontend**: Next.js
- **Backend**: Supabase (database & authentication)
- **AI**: Large Language Model for joke generation
- **Platform**: iOS and Android mobile apps

## Vision

To become the go-to resource for dad jokes worldwide, fostering a community of joke enthusiasts who appreciate the fine art of the perfectly timed groan. Whether you're an aspiring dad joker or a seasoned pun professional, this app provides the tools to elevate your comedy game to new heights of cringe-worthiness.

## Future Enhancements

- **Voice Analysis**: Real-time feedback on vocal delivery
- **Dad Joke Battles**: Competitive mode for joke showdowns
- **Premium Categories**: Exclusive access to the corniest jokes
- **Social Features**: User profiles and joke sharing

## Get Ready

Prepare yourself for maximum dad joke awesomeness. Or maximum dad joke-induced horror. We're not judging – we're here to celebrate the art (or science?) of the dad joke in all its groan-worthy glory!

## How this was built

This app was vibe coded live at an AI Tinkerers meetup to demonstrate the research and product specificiation capabilities of Roo Code. The idea was chosen rather randomly from this [collection of 200+ project ideas](https://github.com/DafnckStudio/DafnckMachine---AGF-2.0/blob/main/01_AI-RUN/Template/Inspiration.md#2-hyperlocal-community-skill-exchange-platform).

Look in the `quick_wizard_templates` folder for examples of the templates that were used by Roo Code to generate the documents in the `init_docs` folder.

The `quickstart-wizard` custom mode in `.roomodes` is what's used to prompt the user for a high level idea, which then triggers the process to generate the `concept.md` which feeds into the `blueprint.md` file, which ultimately results in a `product_requirements.md` file.

This product requirements doc (PRD) is used later to build out the high level tests as described in the `init_docs/testing/acceptance_tests` folder and `docs/testing/master_acceptance_test_plan.md`.

You can also find extensive research that Roo Code conducted using the [Gemini MCP server](https://github.com/aliargun/mcp-server-gemini) in the `init_docs/research/` folder.

In order for this to work, you need to add your Gemini API key to your global VSCode `mcp_settings.json` file or a project specific `.roo/mcp.json` file. See the official [Roo Code documentation](https://docs.roocode.com/features/mcp/using-mcp-in-roo#configuring-mcp-servers) for an explaination for how to set this up.