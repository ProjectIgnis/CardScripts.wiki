This is meant to be a very basic guide for beginners.

This is currently incomplete. Last edit: **22-February-2026**


In this tutorial you will learn:
- how to create a database with your card's properties and where to keep it. **(Done)**
- how to add a card's picture to the game. **(Done)**
- how to create and name a script file. **(Done)**
- how to create a working script with its **initial effect**. **(Done)**
- how to create a trigger effect.  **Done partially**
- how to create a continuous effect.  **(WIP)**
- how to create an ignition effect.  **(WIP)**
- how to test a card.  **(WIP)**

What programs you will need (read [this page](https://github.com/ProjectIgnis/CardScripts/wiki/2-%E2%80%90-Required-programs-and-enviroment-setup#programs-to-use) if you want to know about other options) :
- **Edopro**
- a program to edit databases. Here we will use **DataEditorX**.
- a program to edit scripts. Here we will use **Notepad++**.
- the picture for your card (optional)

For this exercise, we will add to the game both the database and script for the following custom card:

> Deskbot 002+

> Machine/Earth/Tuner/Level 3/ATK 500/DEF 500

> If this card is Normal Summoned: You can add 1 "Deskbot" card from your Deck to your hand. All Machine-Type monsters you control gain 500 ATK and DEF, except this card. Once per turn: You can draw 1 card per each Machine monster you control.


## Creating the database

#### Steps:
1 - Open DataEditorX. If it is not in English, go to the menu that has an `H`, choose the second option, then select English. Then restart the game.

<img width="639" height="209" alt="Captura de tela 2026-02-01 150318" src="https://github.com/user-attachments/assets/1070bd46-fbe6-412e-bd80-41455eca090b" />



2 - Go to `File`, then to `New`.

3 - Select your edopro folder, then select the `expansions` folder. This is where the file will be kept.

4 - Type a name for your file, for example, `mycustoms`, then press `Save`.

5 - In the next screen, if the file was successfully created, DEX will ask you to open it. Select `Yes`.

Now you have a new database file, which is empty because we did not add any cards to it yet.

## Adding a card to the database

The bare minimum information the database needs to identify a card is:
- its name. On DEX, that is added in the big box above the area for a card's picture.
- its passcode/id. On DEX, that is added in the `Code` field.

<img width="1088" height="767" alt="Captura de tela 2026-02-01 151240" src="https://github.com/user-attachments/assets/2f635431-b866-4260-8d66-e825c3e32649" />


#### Steps:
1 - Type the name of the card: Deskbot 002+

2 - Insert its passcode in the Code field: 270270001

3 - Press `Add`.

Note: we're using an 9-digits ID following the [guidelines here](https://github.com/ProjectIgnis/CardScripts/wiki/2-%E2%80%90-Required-programs-and-enviroment-setup#selecting-your-card-id) to avoid conflicts with existing cards in edopro.


The steps above are enough to have the card correctly set in the database, which means that once you restart edopro, you'll be able to find it in the Deck editor. Try it out! You should notice, though, that several details are missing. We will add them in the next step.

### Editing a card in the database

Let's learn how to modify a card's database entry.

#### Steps:
1 - Open DataEditorX

2 - Go to `File`, then to `Open`.

3 - Select your edopro's expansions folder, then select the file we created in the previous step, which should be named `mycustoms.cdb`, then press `Open`.

4 - Fill in all the fields for your card's properties:
- ATK: 500
- DEF: 500
- Attribute: EARTH
- Level: 3
- Race: this is the monster's Type, so we are going to select Machine.
- Archetype: Deskbot (you can either pick it from the dropdown menu or type is value. Since it is 0xab, you would type `ab` in the box for the first archetype.
- Card Type: this is an Effect monster, so check those two boxes. But it also also a Tuner, so you need that checked too.
- OT: this field tells the game the 'availability' of the card. If it is an TCG exclusive card, an OCG exclusive, or a card available in both regions (TCG/OCG), but it also identifies unofficial cards, such as manga, anime, Video Game exclusives, cards from Rush or only from the Speed Duel format, etc. Since this is a custom card, we will choose "Custom".
- Add the text for its effects too: ```
If this card is Normal Summoned: You can add 1 "Deskbot" card from your Deck to your hand. All Machine-Type monsters you control gain 500 ATK and DEF, except this card. Once per turn: You can draw 1 card per each Machine monster you control.```
- Category: categories are used in edopro's Deck editor, as filter for your result in the `Effect` box. This is optional. Considering our card's text, we can select "Search", "Change ATK/DEF" and "Draw".
- Script texts: these are 16 slots for strings that every card can hold. They are called by your script when the card needs to show some text (for example, in a prompt with a Yes/No question, in the description of an effect, etc.). Let's leave them empty for now.

5 - Press the modify button

<img width="1125" height="781" alt="Captura de tela 2026-02-01 154012" src="https://github.com/user-attachments/assets/4bb66bfb-57d7-4e9f-a9f9-7248c59bac37" />


Now that every detail has been added to the database, restart EDOPro. Once you do it, you'll see the card with all of its information correctly set in the Deck editor. 

Note: You might need to check the "Alternate format" option in edopro because now your card is (correctly) labeled as a custom.

### Adding a picture

Pictures are optional because they have no purpose other than being a graphical resource to help identify the card more easily. They don't affect anything else in the game.

#### Steps:
1 - Create/download your picture. It must be either a PNG or JPEG file. Edopro only supports those types of pictures.

2 - Name it after your card's ID. In the previous example, we set as the ID of our card the number 270270001, so your picture for that card should be named `270270001.PNG` or `270270001.JPG` (or JPEG).

3 - In your PC, open edopro's folder and then open the expansions folder.

4 - Create a new folder, inside the expansions folder, called `pics`.

5 - Put your picture file in this folder, then open edopro.

You should now see the picture for your card in the Deck editor and during a duel!


## Scripting the card

#### GetID
The first step, which you'll find in every script is to obtain two variables, which we will call `s` (a table), and `id` (an integer). They are obtained with the GetID function. So the first code lines would be

```lua
local s,id=GetID()
```
Here we call the GetID function using the function call operator `()`, then we store what is returned from that function in two `local` variables (s and id). `s` is a table, unique per card script, where you store all helper functions for this card which includes effects, summoning procedures and everything that is a code specific for this card. `id` holds the card's passcode/ID, if you neeed for some operation (usually used to request its strings, that we could have set in the "Script texts" in DataeditorX)



> Q: Why do we use this line ?

> A: Before GetID() was introduced, scripts often looked like this:
```
function c270270001.initial_effect(c)
	...
end
```
> where you would need to manually reference the `c270270001` table everytime you added something to to the card whose ID is 270270001. That could cause copy-paste errors, mismatched IDs and was just harder to maintain (for example, when a pre-release card had its ID changed to the official one, every occurence of c12345678 would have to be replaced by the new ID).

> With GetID() you get automatic ID binding, a clean namespace and the script is safer to reuse and refactor.

### Initial effect

Almost every card needs an initial effect. That initial effect is defined in a function called `initial_effect` and the game will try to call that for every card when a duel starts, except for Normal monsters that are not Pendulums. If it cannot find it, it gives you an error, which can happenen when:
- the script is not in the correct folders, so the game could not find it.
- the script is not named with the same ID of the card. If your card's ID is 270270001, then its script must be named exactly c + ID + .lua, which is `c270270001.lua` in this case.
- you made a typo and didn't name the function exactly `initial_effect`

The initial effect will be added to this script's table, which we called `s` in the previous step, and it takes 1 parameter, which is a `Card` object. In code, that would be:
```lua
function s.initial_effect(c)

end
```
So now our full script is:
```
local s,id=GetID()
function s.initial_effect(c)


end
```
Having the function for the initial effect properly declared is enough for game to identify the card, even if it is empty just like the code above. Now if you already have your card's database and try to start a duel with it, the game will not give you any errors. The card will still do nothing because we did not script any of its effects yet, but that is the next step!

### First effect

Let's now start with the actual effect of our card. The first part of its text reads as:

> If this card is Normal Summoned: You can add 1 "Deskbot" card from your Deck to your hand.

In yu-gi-oh, this is a Trigger Effect, which means that a certain **event** in required to "trigger" the effect. The event for this specific effect is its summon being successful. We have more than 70 events in edopro's scripting library, each one identifying when a specific action happens in case an effect needs to detect those actions. You can check [this page with a list of all events available](https://github.com/ProjectIgnis/CardScripts/blob/master/constant.lua#L632-L707).

In the script, first we declare a new effect:
```
local e1=Effect.CreateEffect(c)
```
This calls the function `Effect.CreateEffect` with `c` as argument and stores its result (its return value) in a local variable that we called `e1` (here short for "effect 1" or "first effect). The argument `c` passed to this function is the "card that generates the effect" (check the documentation of the CreateEffect function) and here we are passing this card itself as argument, which means that the line above means that "this card (c) is creating this effect (e1)".

Next we need to define the type of this effect. We do so this way:

```
local e1=Effect.CreateEffect(c)
e1:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
```
Effect.SetType is a function that defines the type of the effect (so the game knows later how to use it). Since e1 is our current effect, the line above is saying "we are setting the type of e1 to be a Optional Trigger Effect (EFFECT_TYPE_TRIGGER_O) that only cares about what happens to this card (EFFECT_TYPE_SINGLE)". If the effect was, instead "If a Machine monster is Summoned: You can add 1 "Deskbot" card from your Deck to your hand.", the we would need to replace EFFECT_TYPE_SINGLE by EFFECT_TYPE_FIELD, which indicates that the effect care about the event happening to other cards as well.

For the event, we use EVENT_SUMMON_SUCCESS which is raised by the engine whenever a Normal Summon sucessfully happens (i.e. it is not negated). We do so using the function called SetCode:
```
local e1=Effect.CreateEffect(c)
e1:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
e1:SetCode(EVENT_SUMMON_SUCCESS)
```
This is enough for the game to identify what triggers this effect/when it can be used. But it is not enough to tell it what the effect actually does. For that, we have 4 parts: the condition, the cost, the activation legality, the resolution. Costs and condition might not be necessary, depending on the effect, but activation legality check and resolution are.

The engine will test, in order, condition, cost and activation legality. If they pass whatever they have to test (if they are "true"), then the game decides that the effect can be activated.

Our effect has no condition, so we don't need to worry about that. A condition is something that must be fulfilled in order to activate the effect. An example of effect that would need a condition function would be "If this card is Normal Summoned **while you control no other cards**: You can add 1 "Deskbot" card from your Deck to your hand."

Our effect has no cost, so we also don't need to worry about that. A cost is something that must be paid in order to activate the effect. An example of effect that would need a cost function would be "If this card is Normal Summoned: **You can pay 500 LP**; Add 1 "Deskbot" card from your Deck to your hand."

The activation legality is done (for an activated effect like ours) via the SetTarget function. Here we must do 2 things: we need to tell the game what is required in order to **resolve** the effect and then we need to tell it what to do **when you activate the effect** (not when you are resolving it). This would include things like "Target 1 card", "declare 1 name", etc. First, let's add the activation legality with this code:

```
local e1=Effect.CreateEffect(c)
e1:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
e1:SetCode(EVENT_SUMMON_SUCCESS)
e1:SetTarget(s.target)
```
Here we have SetTarget calling a function named `s.target`, which we haven't declared it so, let's do it. Outside the initial effect, we add it like this:
```
function s.target(e,tp,eg,ep,ev,re,r,rp,chk)

end
```
The signature of that function contains the parameters the game's engine will pass to it when that function is executed and you can learn more about each one of them in [this page](https://github.com/ProjectIgnis/CardScripts/wiki/3-%E2%80%90-Parameter-naming-convention). For now, let's just accept that they are e,tp,eg,ep,ev,re,r,rp,chk.

We also need to add a function for the resolution so the game knows what to call when your effect is resolving. We do so with the SetOperation function, in the following way:

```
local e1=Effect.CreateEffect(c)
e1:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
e1:SetCode(EVENT_SUMMON_SUCCESS)
e1:SetTarget(s.target)
e1:SetOperation(s.operation)
```
`s.operation` also needs to be declared outside the initial effect, and has a similar signature to the function from SetTarget. So we add:

```
function s.operation(e,tp,eg,ep,ev,re,r,rp)

end
```
Last, we need to **register** to this card (c) this effect (e1) that we have declared. We do so by using the RegisterEffect function:
```
local e1=Effect.CreateEffect(c)
e1:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
e1:SetCode(EVENT_SUMMON_SUCCESS)
e1:SetTarget(s.target)
e1:SetOperation(s.operation)
c:RegisterEffect(e1)
```
So, for now, our full script will look like this:

```lua
local s,id=GetID()
function s.initial_effect(c)
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
	e1:SetCode(EVENT_SUMMON_SUCCESS)
	e1:SetTarget(s.target)
	e1:SetOperation(s.operation)
	c:RegisterEffect(e1)
end
function s.target(e,tp,eg,ep,ev,re,r,rp,chk)

end
function s.operation(e,tp,eg,ep,ev,re,r,rp)

end
```

In the next steps, we will add the actual body of the s.target and s.operation functions, so the game knows exactly what must be done for this effect.