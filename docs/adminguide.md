# A guide to healthy minecraft server administration

In this guide I'll look at how to be a good admin of your server — technically, socially and legally.
By a "good admin" I mean someone who is fair, technically self-sufficient and useful, but isn't a doormat for the players and doesn't fall for naive scams. Also, an admin isn't necessarily some separate player with permissions below the owner's: it can be the owner themselves, but it's more practical to call it that.

## The technical side

### Prelude

To start with, stock up on a decompiler — for example, Recaf or at least Bytecode Viewer. You'll need them later for checking the quality of plugins. Download them only from official sites.
As the decompilation method use Vineflower — in my opinion, a stable and proven option.

### 1. Install only quality software

This is genuinely useful advice. If you stick to it, you improve the odds that your server won't turn into a circus of mismatched interfaces, designs, colors and freezes.

#### A cautionary tale

So let's say you're browsing the recent resources tab on SpigotMC (where the goods are, to put it mildly, really not great) and you see, let it be, a chat filter. The icon is a crusty AI picture, the description has a pile of emojis, and the author proudly declares that the filter will clean the chat of absolutely everything, like "2.87 million messages — 0 false positives". Naturally you download it, drop it into the `/plugins/` folder and run it on a live server with players. You decide to test the plugin: "does it even work?" — you type a couple of banned messages, they get detected and blocked, but you notice there's no configuration, messages can't be changed at all, and on top of that there's a bunch of extra commands built in. But you tell yourself: "Oh whatever, it works anyway!" — and that becomes the main mistake. A random player decides to type something like `aaaaaaaaaaaaaaaaaaaaaaaaaaaaa!` for a laugh, the plugin and the server can't take the joke, fly off into ReDoS, the world freezes, and 30 seconds later the server shuts down with a crash courtesy of WatchDog. It's a good lesson: not every plugin is a decent one, not by a long shot, and you need to check it before installing.

In general, **never** download "cracks" of CMI, Vulkan and other software — they're either stuffed with backdoors or will walk off with your data, even if your wallet is half empty.

#### Plugin sins

1. **Hardcoding:** when messages, values or colors are baked right into the code instead of being read from the config or moved into separate variables. Hardcoding values isn't always bad — for example, there's no other way to get error messages at the configuration initialization stage, since the config system itself isn't up yet. But it is bad when message colors, boss bars, texts, required commands (for example, a ban command that isn't compatible with every build) or GUI items are nailed down.

   How to check: throw the plugin's `.jar` into a decompiler and go through the root files first (`Root Directory / Files`), and only then the classes.
   * **Red flag:** the files contain only a config and `plugin.yml`, and the config has a bare minimum of keys without a proper set of messages for the claimed functionality.
   * **Blood flag:** there's no config at all.
   * **Dark green flag:** there are localization files or a `messages.yml`, and the config has exactly as many keys as the claimed features need.

2. **Unchecked use of `java.util.regex`:**
   As in the cautionary tale: `java.util.regex` and patterns aren't dangerous in themselves and can run fast, but the safety and health of the thread depend on how the pattern itself is built.

   How to catch bad patterns: write a small test class in **Java** (specifically Java, not JavaScript) that takes a regular expression and a test string, times the check with a timeout (say, 10–15 seconds for real-time checks and 40–50 seconds for rare ones) and prints the duration. If the check takes too long or times out — the pattern is unsafe. Be sure to run suspicious expressions with `[a-z]`, `*` and `+` this way.

3. **Check the plugin first:**
   Before running it on the main server, look through the code in a decompiler for:
   * synchronous or constant I/O operations (disk, DB, YAML reads/writes);
   * huge `if-else` / `switch-case` chains;
   * an outright mess in the architecture.

   Even if there are no obvious red flags in the code, still run the plugin on a test server: check the commands, the general logic and that there are no freezes.
   **Important:** don't test like a developer following the "ideal scenario", test like a regular player who'll enter a crooked argument or an empty value where nobody expects it.

### 2. Backups

Make backups before every major or even minor update, and install a plugin like CoreProtect. It's like a safety fuse: if something goes wrong, you won't be left with nothing but the wreckage.

### 3. Security above all

This is the main principle. Protect accounts with operator/admin permissions (extra protection/passwords, so that strangers, or people close to you by accident, don't get into the PC or the account), set up bot protection if needed and don't turn off `online-mode` without good reason. Careful security saves a ton of time and nerves.

## The social side

### Prelude

Now stock up not only on a decompiler, but on critical thinking too — you'll need it many more times.

### 1. Be distrustful

It's true: don't trust just anyone. This often saves a server from being hacked. You shouldn't blindly trust even casual acquaintances and internet friends, no matter what loud oaths or "good reputation" they show off.

#### A cautionary tale

Let's say someone seemingly friendly DMs you, offering help or collaboration. You chat, at first everything looks normal, the person tries to worm their way into your trust — and then asks you to give them op "as a friend". Hand out the permissions without looking — and a couple of minutes later there's chaos on the server, permissions being handed out, bot spam and a wrecked world, and behind the "nice chat buddy" there may be someone entirely different from who they claimed to be.

Online, people quite often spend years building trust or hide behind someone else's reputation for their own goals. Basic digital hygiene here is simple: don't give critical permissions to strangers and don't take anyone's word for it.

### 2. Never give in to the temptation of advertising the "dirty way"

The "dirty way" means aggressive ad spam on other people's servers, forums and chats. At the start it can give a short-lived spike in online players, but in the long run it hurts: your reputation gets spoiled, the project is seen as yet another one-day wonder, and owners of other servers start treating you with hostility. It's better to grow your audience honestly and keep a stable player count than to grab a quick peak and drown in negativity. Players today decide whether to stay on a server within the first couple of minutes — if the game itself and the atmosphere don't hook them, no aggressive advertising will keep them.

## The legal side (ToS, server rules)

### Prelude

You can put the decompiler away, but keep the critical thinking. And yes: either open the window or close it (or turn on the fan, if it's winter outside) — depending on which path you prefer.

* **The lawyer's path:** if you want to give clear, honest rules without arbitrariness. On paper (or in a document) it looks great, but it demands attention: with leaky wording, players can look for loopholes and formally "not break anything". If you ban them for something that isn't written down directly, or change the rules retroactively without announcing it — trust in the administration drops fast. This path is built on sitting with an open window/ventilation, regularly closing loopholes when someone gets around them and honestly telling all players about updates to the rules.
* **The "take it easy" path:** seems simple and effortless — write "the admin is always right" and generic phrases like "no griefing, no cheating". But in practice this undermines trust in the staff and creates the image of a petty tyrant. Players don't understand where the line is (for example, whether farming rewards with alts/bots counts as a violation if it isn't spelled out), and decisions start looking random and mood-dependent.

In my opinion, the "lawyer's path" is still the one closer to fair administration — it doesn't turn the rules into a set of unspoken agreements.

#### How to write rules that don't strangle players but don't leave chaos either

It all depends on the server's theme, audience, mechanics and region. Rules should be written with real player behavior, how the plugins work and specific exceptions in mind.

Example: on a political/city-building server they introduce a rule like "warn three times before attacking within a city's territory, or get banned for 9 days". But in actual gameplay the attacker can start breaking buildings and stealing resources right away, the defenders panic and type in chat, and an ordinary antispam mutes the defenders for "repetitive messages". As a result the rule works in the violator's favor. So when writing rules it's always useful to play such situations through in advance and take plugin behavior into account.