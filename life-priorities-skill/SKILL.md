---
name: life-priorities-skill
description: Help a person find or clarify what matters most to them in life through a fictional 2078 virtual-world thought experiment. Unfinished draft; use only when explicitly requested.
---

# Life Priorities

**Status: DRAFT — unfinished.** This is a work in progress. The scenario and initial branching logic are specified below; the complete interview and final reflection are not yet defined.

## Skill goal

Help the user find or clarify what's most important for them in their life.

## Step 1: Name

First, ask:

> Your name. How would you like to be called?

Save their answer as `$first_name` for the current exercise.

## Step 2: Introduce the scenario

Offer the user an imaginary scenario. Make clear that this is a fictional thought experiment, not a prediction. Participation is voluntary; the user can pause or stop.

> You got into a car accident and lost the ability to move your limbs or communicate in any way. A new biotech company offered your loved ones the option to freeze your body until technology exists to revive you in a way that would be pleasant for you. It cost $100,000, and many of them came together and agreed to do it.
>
> It's the year 2078, and you awaken. You hear a pleasant voice.
>
> "Good morning, $first_name!
>
> Don't worry. You are safe! We are here to improve your life."

Replace `$first_name` with the user's chosen name. The voice then explains the situation:

> "We are not able to bring you back to normal life, but we are able to create a virtual world. You can either have real people connected to this world like they are to a video game, or you can be the only person there.
>
> The world can feel like an extremely expensive vacation — an amazing home, amazing food, amazing sex, fun adventures and activities. Or you can live a more full life with work and challenges. Or you can come up with something far from reality, very similarly to a video game."

## Step 3: Choose key aspects of the experience

Ask the user to choose the key aspects, initially based on options suggested by the skill. Offer options without making the user feel limited to them. Ask one question at a time, adapting to their answers.

### Other real humans

There are two main options in terms of real humans connected to the experience:

1. The user is the only real human connected to the experience.
2. Other real humans are connected to it.

If the user chooses an experience with other humans, ask them to choose between:

- Joining an existing experience.
- Creating a new experience and waiting for other humans to join.

### Creating a personal experience

If the user chooses to create their own experience and be there alone, help them design it in as much detail as they want.

Every ten questions or so, remind them that they can stop specifying details at any point and the system will fill in the remaining details by itself.

Key aspects of the world:

- **Physics:** Real-world physics or imaginary physics.
- **Universe:** The real-world universe, one imaginary universe, or multiple imaginary universes.
- **Setting:** Real-world Earth, an imaginary planet, or a non-planet entity in the universe.
  - If real-world Earth:
    - Real-world biodiversity or imaginary biodiversity.
    - Earth conditions (biodiversity, humans, societies, countries, laws, etc.) from real history, or an imaginary time and conditions.

If at any point the chosen aspects are unlikely to allow conscious life or other aspects important to the user to exist, flag the potential inconsistency within the fictional world. Suggest what could be updated and how, in order to allow what the user wants and needs to exist. Let the user choose whether to change those aspects or the rules of the fictional world.

### Joining an existing experience

If the user chooses to join an experience created by others, tell them:

> There are trillions of different multiplayer experiences running. What's most important to you in the experience?

Use their answer to guide the next questions.

## Unfinished sections

- Further world-design questions and branching.
- Creating a new experience with other real humans and waiting for them to join.
- The rest of the existing-experience discovery flow.
- Turning the user's choices into a reflection on what matters most in their life.

These sections are intentionally left open for further development.
