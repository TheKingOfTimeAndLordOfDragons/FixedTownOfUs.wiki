# Game Modes Table
| Game Mode |
|:-------------:|
| [Classic](#classic-game-mode-settings) |
| [All Any](#all-any-settings) |
| [Killing only](#killing-only-settings) |
| [Cultist](#cultist-settings) |

# Game Mode Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Game Mode | What game mode the next game will be | Classic / All Any / Killing Only / Cultist | Classic |

-----------------------
# Classic Game Mode Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Min Neutral Benign Roles | The minimum number of Neutral Benign roles a game can have | Number | 1 |
| Max Neutral Benign Roles | The maximum number of Neutral Benign roles a game can have | Number | 1 |
| Min Neutral Evil Roles | The minimum number of Neutral Evil roles a game can have | Number | 1 |
| Max Neutral Evil Roles | The maximum number of Neutral Evil roles a game can have | Number | 1 |
| Min Neutral Killing Roles | The minimum number of Neutral Killing roles a game can have | Number | 1 |
| Max Neutral Killing Roles | The maximum number of Neutral Killing roles a game can have | Number | 1 |

-----------------------
# All Any Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Random Number of Impostors | Whether there are a random number of Impostors | Toggle | True |

-----------------------
# Killing Only Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Neutral Roles | How many neutrals roles will spawn | Number | 1 |
| Veteran Count | How many Veterans will spawn | Number | 1 |
| Vigilante Count | How many Vigilantes will spawn | Number | 1 |
| Add Arsonist | Whether Arsonist will be added to the role list | Toggle | True |
| Add Plaguebearer | Whether Plaguebearer will be added to the role list | Toggle | True |

-----------------------
# Cultist Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Mayor | The percentage probability of the Mayor appearing | Percentage | 0% |
| Seer | The percentage probability of the Seer appearing | Percentage | 0% |
| Sheriff | The percentage probability of the Sheriff appearing | Percentage | 0% |
| Survivor | The percentage probability of the Survivor appearing | Percentage | 0% |
| Number Of Special Roles | How many special roles will spawn | Number | 4 |
| Max Chameleons | The maximum number of Chameleons that can spawn | Number | 3 |
| Max Engineers | The maximum number of Engineers that can spawn | Number | 3 |
| Max Investigators | The maximum number of Investigators that can spawn | Number | 3 |
| Max Mystics | The maximum number of Mystics that can spawn | Number | 3 |
| Max Snitches | The maximum number of Snitches that can spawn | Number | 3 |
| Max Spies | The maximum number of Spies that can spawn | Number | 3 |
| Max Transporters | The maximum number of Transporters that can spawn | Number | 3 |
| Max Vigilantes | The maximum number of Vigilantes that can spawn | Number | 3 |
| Initial Whisper Cooldown | The initial cooldown of the Whisperer's Whisper button | Time | 25s |
| Increased Cooldown Per Whisper | The amount of time the Whisperer's whisper cooldown increases by per Whisper | Time | 5s |
| Whisper Radius | How wide the whisper radius is | Multiplier | 0.25x |
| Conversion Percentage | The percentage someone is leant towards being converted (addition not chance) | Percentage | 25% |
| Decreased Conversion Percentage Per Conversion | The percentage decrease of the conversion percentage with each conversion | Percentage | 5% |
| Initial Revive Cooldown | The initial cooldown of the Necromancer's Revive button | Time | 25s |
| Increased Cooldown Per Revive | The amount of time the Necromancer's revive cooldown increases by per Revive | Time | 25s |
| Maximum Number Of Reveals | The maximum number of times the Seer can reveal someone | Number | 5 |

-----------------------
# Map Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Choose Random Map | Whether the Map is randomly picked at the start of the game | Toggle | False |
| Skeld Chance | The percentage probability of the Skeld map being chosen | Percentage | 0% |
| Mira HQ Chance | The percentage probability of the Mira HQ map being chosen | Percentage | 0% |
| Polus Chance | The percentage probability of the Polus map being chosen | Percentage | 0% |
| Airship Chance | The percentage probability of the Airship map being chosen | Percentage | 0% |
| Submerged Chance | The percentage probability of the Submerged map being chosen | Percentage | 0% |
| Auto Adjust Settings | Whether the Settings of the game are auto adjusted depending on the map | Toggle | False |
| Half Vision on Skeld/Mira HQ | Whether the Vision is automatically halved on Skeld/Mira HQ | Toggle | False |
| Mira HQ Decreased Cooldowns | How much less time the cooldowns are set to for Mira HQ | Time | 0s |
| Airship/Submerged Increased Cooldowns | How much more time the cooldowns are set to for Airship/Submerged | Time | 0s |
| Skeld/Mira HQ Increased Short Tasks | How many extra short tasks when the map is Skeld/Mira HQ | Number | 0 |
| Skeld/Mira HQ Increased Longt Tasks | How many extra long tasks when the map is Skeld/Mira HQ | Number | 0 |
| Airship/Submerged Decreased Short Tasks | How many less short tasks when the map is Airship/Submerged | Number | 0 |
| Airship/Submerged Decreased Longt Tasks | How many less long tasks when the map is Airship/Submerged | Number | 0 |

-----------------------
# Better Polus Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Better Polus Vent Layout | Optimises Vent Layout on Polus | Toggle | False |
| Vitals Moved to Lab | Whether the Vitals panel is moved into the Laboratory | Toggle | False |
| Cole Temp Moved to Death Valley | Whether the cold temperaure task is moved to death valley | Toggle | False |
| Reboot Wifi and Chart Course Swapped | Whether the Reboot Wifi and Chart Course swap locations | Toggle | False |

-----------------------
# Custom Game Options
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Camouflaged Comms | Whether everyone becomes camouflaged when Comms are sabotaged | Toggle | False |
| Impostors can see the roles of their team | Whether Impostors are able to see which Impostor roles their teammates have | Toggle | False |
| Dead can see everyone's roles and Votes | Whether dead players are able to see the roles and votes of everyone else | Toggle | False |
| Game Start Cooldowns | The cooldown for all roles at the start of the game | Time | 10s |
| Parallel Medbay Scans | Whether players have to wait for others to scan | Toggle | False |
| Disable Meeting Skip Button | Whether the meeting button is disabled | No / Emergency / Always | No |
| Enable Hidden Roles | Whether hidden roles are added to the role selections | Toggle | True |
| First Death Shield Next Game | Whether the first player to die gets a shield for the first round next game | Toggle | False |
| Neutral Evils Win Ends Game | Whether a Neutral Evil role winning ends the game | Toggle | True |

-----------------------
# Task Tracking Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| See Tasks During Round | Whether people see their tasks update in game | Toggle | False |
| See Tasks During Meetings | Whether people see their task count during meetings | Toggle | False |
| See Tasks When Dead | Whether people see everyone's tasks when they're dead | Toggle | False |

-----------------------
# Block Game Ending Settings
| Name | Description | Type | Default |
|----------|:-------------:|:------:|:------:|
| Power Crewmates Block Game End | - | Toggle | False |
| Block Game End If Sheriff Is Alive | - | Toggle | False |
| Block Game End If Veteran Is Alive | - | Toggle | False |
| Block Game End If Mayor Is Alive | - | Toggle | False |
| Block Game End If Swapper Is Alive | - | Toggle | False |
| Block Game End If Crew Tiebreaker Is Alive | - | Toggle | False |