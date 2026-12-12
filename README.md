# World Updater (an extension I made out of boredom)
please don't treat me like a super professional dev

also, before reading this, please jump to the IMPORTANT CONSIDERATIONS section at the bottom of the text!

below is everything you need to know, going from the top to the bottom of the extension's UI. but first, there are few screenshots (ill add more i think)

## Screenshots
a simple time tracker

![img1](https://github.com/coki333333-cmyk/world-updater/blob/imgs/2026-12-06_02-45-16_screenshot.png?raw=true)


![img1](https://github.com/coki333333-cmyk/world-updater/blob/imgs/2026-12-06_02-45-30_screenshot.png?raw=true)

notes: this is a [sillytavern](https://github.com/sillytavern/SillyTavern) extension

## Show init. messages
The very first checkbox inside the extension. Unchecking it stops the startup popup messages from appearing every time you launch SillyTavern.

## Profiles
You will see a dropdown with the profile name, a pencil icon, New, and Del in the same row:
- Dropdown: Switch between your profiles.
- Pencil: Rename the current profile.
- New: Create a fresh default profile.
- Del: Delete the current profile (you cannot delete the last remaining one).

Right below that, there are Save to PC" and "Load from PC." I honestly highly recommend saving your profiles to your PC because this extension has no automatic backup feature. Remember that saving a profile automatically removes your API key and chat outputs, so it is safe to share with others.

The extension scans imported profiles for dangerous external links, but do not trust the safeguard 100%. Always check the JS code before importing. The extension has no real restrictions, so please be careful.

### RECOMMENDED
I added a RPG based profile, you may check it [here!](https://github.com/coki333333-cmyk/world-updater-examples/blob/profiles/wu_profile_scriptpowerlevel.json)

Here's an example of time tracking in JS in [here](https://github.com/coki333333-cmyk/world-updater-examples/blob/profiles/wu_profile_time__imported_.json)

Another tracker, but now you use a secondary AI to track locations! [Its still unfinished but works](https://github.com/coki333333-cmyk/world-updater-examples/blob/profiles/wu_profile_location_tracker.json)

## Tools
Basically, an extension inside an extension. Click on the "+ Import" button and select a valid .js tool file.
[The files are going to be updated and added constantly here](https://github.com/coki333333-cmyk/world-updater-examples/tree/main)

### RECOMMENDED TOOLS
[My RP tools](https://github.com/coki333333-cmyk/world-updater-examples/blob/main/myrptoolsmin.js)
[Silly Timezone](https://github.com/coki333333-cmyk/world-updater-examples/blob/main/minsillytimezone.js)

## API
- Use current connection profile: If checked, the extension uses the AI you are already connected to in SillyTavern. Using a cloud AI shouldn't be a problem unless you pay per request instead of per token.
- API URL: Shown when the box above is unchecked. It points to your localhost or any OpenAI-compatible link.

## AI Parameters
(This is only a small summary. I suggest searching online for better explanations because this is probably the worst explanation ever!)

1. Temp: Controls the creativity of the AI output.
2. Max Tokens: Sets the maximum length of the output.
3. Top P: AKA "Nucleus Sampling," higher values let the AI pick the next word from a wider list of good options.
4. Top K: Increasing the value (like 20) allows the AI to choose from its top 20 guesses. (I think?)
5. Min P: This makes the AI look at its best guess and delete any options that are not very close to it. (Increasing the value makes the AI use only the absolute best guesses).
6. Freq Pen: AKA "Frequency Penalty," it prevents the AI from repeating the same words constantly. Setting it to 0 means the AI can repeat the same word constantly.
7. Pres Pen: AKA "Presence Penalty," it's basically, if you set this to 0, the AI stays very focused on the current topic. If you increase it slightly (like 0.2), the AI will try to explore new topics. A max value makes the AI jump to random topics.
8. Rep Pen: AKA "Repetition Penalty," it stops the AI from copying your words and looping its own sentences.

### History depth
It stays in the grid of the AI Parameters. This setting is saved per step (not per profile). It sets how many recent chat messages are pulled into the `chat_history`. For example, if you set the value to 3, only the three most recent messages from your SillyTavern chat will appear in `chat_history`.

## History Format
This is how your SillyTavern chat is formatted when sent to the AI or your JS blocks: Plain Text, JSON Array, Markdown, or Custom (using `{{name}}` and `{{message}}`). Personally, I prefer Markdown.

### Markdown (Example)
```
"messages": [
  {
    "role": "user",
    "content": "### Sayori\nHello! How are you today?\n\n---\n\n### Monika\nI am doing great, thank you! What about you?"
  }
],
```

### JSON (Example)
```
"messages": [
  {
    "role": "user",
    "content": "[\n{\n\"character\":\"Kuki\",\n\"text\":\"Hello! How are you today?\"\n},\n{\n\"character\":\"Bot\",\n\"text\":\"I am doing great, thank you! What about you?\"\n}\n]"
  }
],
```

---

## Automation Trigger
Controls when the extension automatically runs (this applies to all tabs and steps in the profile).

### Let blocks decide
The extension works normally. Each prompt block will trigger depending on its own setting. If you set a prompt block to trigger After User, then that specific block will only work if you send a message, but not when the AI sends one.

### Run after AI message
All prompt blocks will strictly run only after a character/AI finishes its reply. It ignores the individual prompt block settings.

### Run after user message (Before AI)
All prompt blocks will strictly run only after the user finishes their reply. Just like the previous option (Run after AI message), it ignores the individual prompt block settings.

### Manual Only
The extension will not work automatically. It only works if you manually click the 'Run' button.

## Chat history filter
Each step has its own Chat history filter. When enabled, it runs a small JS script on every chat message before `chat_history` is built. You can use this to clean up, remove, or replace text (just make sure your code returns a string, like `return text;`).

## Macros Reference
This is a quick reminder of the built-in macros you can use in text blocks. Normal SillyTavern macros like `{{char}}`, `{{user}}`, and `{{getvar::...}}` also work. If you try to use a SillyTavern macro and it doesn't work, the extension might have a logic problem, and you can open an issue on GitHub.

### {{chat_history}}
The last chat messages (the amount depends on your History Depth setting). You can also override the filter directly in the text like this:
- `{{chat_history::all}}`
- `{{chat_history::user}}`
- `{{chat_history::char}}`
- `{{chat_history::CharName}}`

### {{previous_output}}
The output from the previous JS block or previous step.

### {{ai_output}}
The latest AI response in the current chain run.

### {{failed_output}}
The AI output that failed validation (if you are using the Expectation config).

### {{mes}}
The text of the very last chat message.

### {{id_weather}}
Inserts the raw content of whichever block has the ID `weather`.

## Notes
This is a plain-text box where you can write whatever you want.

## Tabs, steps, and prompt blocks
Each tab holds steps, and each step holds prompt blocks. Tabs are great for separating different workflows. For example, tab 1 for tracking time/weather, tab 2 for character mood.

The extension runs step 1 across all tabs first, then step 2 across all tabs, and so on. Inside the same step number, blocks that use the AI run before JS-only blocks.

### Universal blocks
A special tab where prompt blocks are automatically included in every step across every tab.

### Tab options
1. + Add: Adds a new tab.
2. Rename: Renames the current tab.
3. Move Tab: Shifts the tab left or right. Remember that the execution order is from left to right.
4. Del: Deletes the current tab.

### Copy all steps
Copies every step in the current tab to your clipboard formatted as markdown (useful for sharing or asking an AI for help).

### Steps
1. + Add: Creates a new step in the current tab.
2. Checkbox: Enables or disables the step.
3. Step name: A text box where you can name the step freely.
4. Order (0–255): Sorts the steps inside the tab (lower numbers run earlier). I hope no one has to use more than 256 steps!
5. 'X' button: Deletes the step.

## Refresh button
Reloads the extension UI if something looks stuck.

## Prompt Blocks

### Role
1. System
2. User
3. Assistant
4. Custom (lets you type your own role name)

### JS
The checkbox with `JS` next to it turns the block from a normal text prompt into a JavaScript block.

### Order
Controls the order of a prompt block. Lower numbers mean it is injected earlier, just like SillyTavern's lorebook. Order 0 means that prompt block is going to be the very first one injected to the AI or executed as JS. It ranges from 0 to 255.

### Fullscreen
Opens the fullscreen editor. Honestly, it doesn't replace real text editors like Sublime or Geany.

### Delete button
It's an X, and it deletes the block. That's all.

### Trigger
1. Always: Runs after any new message.
2. After User: Runs only if the last message was from the user.
3. After (any) Char: Runs only if the last message was from a character/AI (not the user).
4. When condition is true: Adds an "If JS" box. The block will only run if your JS returns `true`. For example:

```js
if (!lastMsg || !lastMsg.mes) return false;
return /<il>[\s\S]*?<\/il>/i.test(lastMsg.mes);
```
This condition means: Return true *only* if the last message contains `<il>` and `</il>`. Otherwise, the prompt block will never run. (Note: even if you use this condition, you can still choose if the main block is AI or JS).

5. Never: The prompt block is disabled.
6. After char: This option works only if you are inside a group chat. It allows the block to trigger ONLY after a specific character speaks.

### Except
This shows up when you select "Always" or "After (any) char". It creates an exception for specific characters. If you want to exclude multiple characters, write their names separated by commas.

### ID
This field only accepts numbers and lowercase letters. If you write an ID (example: `prompt123`), you can type `{{id_prompt123}}` in another AI block to inject its content. Or, you can inject it into a JS block by typing `await require('prompt123')`.

### Other stuffs
1. Size Counter: The counter between the color field and ID field shows the current tokens for text blocks, or the byte size for JS blocks (it may not be 100% accurate).
2. Color field: Allows you to write any color in hex format (like `#ffffff`) to color-code your blocks.
3. Copy Block List: Copies the current step to your clipboard as Markdown.

## Run | Stop
This button has two states. If the extension is actively running, the button will show 'Stop', which stops all tabs quickly. Otherwise, it should show 'Run', which manually starts the chain.

## Output
Shows the step's last result. You can edit it directly. Editing it updates the saved output (and immediately updates the step's chat variable if you have one set).

### Output Filter
Opens the Output Filter in JS. If enabled, it receives the output text. Whatever string you `return` will replace the step's output before it saves.

## Log
Opens a log window showing which tabs/steps ran, any JS or API errors, retries, and saved variables. Do not worry about the log size; it has a limit. You can also click the 'Clear log' button anytime.

## Expectation config (Auto-Retry)
The first JS field checks the AI's output. It must return `true` to accept the output, or `false` to reject it and force the AI to retry.

### Correction message
If enabled, when the AI fails the expectation check, the prompt blocks are executed again, and this correction message is injected as an extra message to scold the AI. The correction message supports `{{failed_output}}`, `{{ai_output}}`, and `{{previous_output}}`.

### Max retries
Default is 3. Setting it to 0 means infinite retries until you click Stop. If you use a paid API, I highly recommend not using infinite retries!

## Save to variable / Advanced (JS)
Here, you can execute JS or simply save the output into a SillyTavern variable. Type a variable name (like `weather` — please do not use `{{` or `}}`), and the step's output is saved there. You can then use `{{getvar::weather}}` anywhere in SillyTavern. The trash button deletes that variable from the current chat.

The "Advanced JS" checkbox allows you to run custom JavaScript code after the step finishes instead of just saving to a single variable (for example, you can save multiple variables, run slash commands, or fire custom popup alerts).

## UNDER CONSTRUCTION

In this section, I will write a guide on what you have to do for each prompt block. Please be patient! But, Here are the variables available for each script type:

### JS prompt block
`previous_output`, `ai_output`, `chat_history`, `mes`, `variables`, `substituteParams`, `idMap`, `require`, `generate`, `tool`

### When condition is true
`chat`, `lastMsg`, `variables`, `previous_output`, `ai_output`, `substituteParams`, `chat_history`, `idMap`

### Chat history filter && Output filter
`text`

### Expectation script
`text`, `previous_output`, `ai_output`, `variables`, `tool`, `context`, `substituteParams`, `idMap`

### Correction message
`failed_output`, `previous_output`, `ai_output`, `chat_history`, `variables`, `tool`

### Advanced save
`resultText`, `ai_output`, `context`, `substituteParams`, `toastr`, `idMap`, `tool`, `variables`

---

# LLM + connect online API to localhost
i strongly recommend using local LLM over cloud's if you have at least 8 gb of ram and use linux. (youre probably thinking that you need a very powerful pc to run an LLM. actually, you don't need to get a very powerful pc to use local LLM.)

my LG425 laptop specs:

CPU: i3-2330M

RAM: 4+4 DDR3 (8GB)

GPU: Mesa Intel(R) HD Graphics 3000

what i've run: [google_gemma-4-E4B-it-Q3_K_M](https://huggingface.co/bartowski/google_gemma-4-E4B-it-GGUF/blob/main/google_gemma-4-E4B-it-Q3_K_M.gguf)

however, i don't use windows. i use arch linux + window manager JWM. instead of traditional swap, i use zram. (12GB of Zram)

if you're using windows 10 or 11 on a similar or older pc, i doubt *just* a little you'll be able to run LLM, worth trying tho.

i use [koboldcpp](https://github.com/LostRuins/koboldcpp/releases/tag/v1.125.1). specifically koboldcpp-linux-x64-oldpc (because my laptop is very old)

## Connect an online api to localhost
if you really dont have a good computer, and dont want to spend money on expensive models just to use the world updater, and dont want to constantly switch between profile connections, theres another option, that is hosting online api directly to localhost.

i created a python script specifically for this situation BUUUT, i personally think there're safer alternatives.

im not asking you to trust me, currently the script isn't unsafe, but it may not work correctly depending of your  OS/distro

im just one single person working on this project and unfortunately i dont have anyone helping me with coding or testing so i have no betatesters. =(

script: https://github.com/coki333333-cmyk/online2local

the dependencies are inside the .txt requires, im too lazy to give better instructions and honestly whatever i dont even think this project is going to be famous my english skills are simply vanishing while i write that anyway thats all 


---

# UPDATES SEC.

## rev 1b (bug)
rev 1a > If user imported an invalid .JS, the extension would simply hide its pop-up and save it into user's profile anyway, causing the extension to trigger the same error every time user open a chat or open/reload SillyTavern

```
          if (typeof $toolWrapper !== 'undefined') {
            $toolWrapper.hide();
          }
        }
      }
      if (nameChanged) {
        saveSettingsDebounced();
      }
```

rev 1b fixes that:

```
          
          if (typeof $toolWrapper !== 'undefined') {
            $toolWrapper.remove();
          }
          $(`#wu_tool_m_${index}`).remove();
          
          p.custom_tools.splice(index, 1);
          
          const newPopped = new Set();
          for (let idx of poppedOutTools) {
            if (idx > index) newPopped.add(idx - 1);
            else if (idx < index) newPopped.add(idx);
          }
          poppedOutTools.clear();
          newPopped.forEach(idx => poppedOutTools.add(idx));
          
          index--;
          nameChanged = true;
```

### info
inside `async function Loadtools() {` line 405 to 426 (Sublime Text)

## rev 1b (bug)
Messages from user was triggering after world updater's chain, it's not a critical bug but whatever duh
since it's a bug in the same day as the previous, i keep the rev as '1b'

```
// before ai
  eventSource.on(event_types.MESSAGE_SENT, async () => {
    const settings = extensionSettings[MODULE_NAME];
```

fix:

```
// before ai
  eventSource.on(event_types.USER_MESSAGE_RENDERED, async () => {
    const settings = extensionSettings[MODULE_NAME];
```

### info
line 3532 (Sublime Text)


## rev 1c

### bugs
1. incorrectly amount of tokens being counted

2. removed the auto "return" detection inside the expectation message (extremely problematic) in the place, i added a JS checker

### improvements
1. performance and size of files

2. small UI changes

3. settings.html and editor.css were correctly organized
 
4. lorebooks are now possible, being attached by using {{wiAfter}} or {{wiBefore}}

(unfortunately i forgot to save the code's modification lol)

---

# IMPORTANT CONSIDERATIONS
this extension is 100% free and open-source. you have no obligation to credit me or pay for this, though you can follow me on reddit! =)

please do not blindly trust any JS tool or code. be careful with what you write or load in JS. this extension has no safeguards to stop you from running any code, so please be extremely careful.

for non coders, do they really have to know programming language to use that extension? and the answer is...

yes, unfortunately...



just kidding!

*Made with love by Kuki!* 
*クキ☆が☆心☆を☆込めて☆作った!*
