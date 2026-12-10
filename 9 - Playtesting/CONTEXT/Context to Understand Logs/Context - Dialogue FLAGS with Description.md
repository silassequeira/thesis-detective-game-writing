FLAG_ELARA_NOT_REMEMBERING_ARTHUR - This flag is fired the first time that the player directly asks if Elara has ever seen Arthur.

FLAG_ELARA_KNEW_ARTHUR - Player establishes that Elara knew Arthur from sight at the Greenmarket.

FLAG_ELARA_WORKS_AT_MARKET - Player establishes that Elara works in the Greenmarket. 

FLAG_KAE_RESPOSIBLE_AUGUST_INCIDENT - Player was able to establish a valid reason for Kae to possibly be the one responsible for trying to mug Arthur in august. Slip event fires additionally the flag "FLAG_KAE_KNEW_ARTHUR".

FLAG_KAE_PRIOR_CRIMINAL - Player was able to Inquiry him with his criminal record. 

FLAG_KAE_KNEW_ARTHUR - Player establishes that Kae knew Arthur. 

FLAG_FINANCIAL_ISSUES - Player is able to establish the income incompatibility. The player needs to establish E23 (Elara works at the Greenmarket and the salary is very low), use ARK that states that he's currently unemployed or use X2 to establish the street price range for the Moon drug.

FLAG_KAE_UNEMPLOYED - Player's able to get a confirmation out of Kae directly, where Kae confirms that he's unemployed. 

FLAG_KAE_FOOTPRINTS - Player makes a combination where he uses E21R and ARK, creating a possible basis that puts Kae in the crime scene based on his potential Boots and possible footprint found in the crime scene.

FLAG_KAE_LIED_ABOUT_EMPLOYEMENT - Player needs to confront directly Elara within the "CHAIN_ELARA_FINANCIAL" establishing that Kae is in fact unemployed and lied to her.

FLAG_ELARA_AWARE_KAE_CRIMINAL_AREA - For this flag, the player needs to present evidence that uncovers that he's actually the criminal around the area, such as (F1, L1). But would help if previously the player established the flags for either: FLAG_FINANCIAL_ISSUES;  

FLAG_KAE_FALSE_ALIBI - This flag the player confronts either Elara or Kae, with the evidence that contradicts his statement E19R, with E23R, establishing that he did in fact lie about her having to work that morning, making his statement false of that night false and damaging his credibility for both their whereabouts during that night.  

FLAG_KAE_GUN_OWNER - This flag establishes that the player when using E1R is aware that Kae is the owner of the revolver.

FLAG_BULLET_SHOT_FROM_GUN - This flag establishes that the player is aware that the bullet E2R was shot using the gun owned by Kae, with that bullet killing Arthur.

FLAG_KAE_WIPED_GUN - This flag comes later on after establishing that Kae as lied either: FLAG_KAE_LIED_ABOUT_EMPLOYEMENT OR FLAG_KAE_FALSE_ALIBI OR FLAG_FINANCIAL_ISSUES, and the player uses E1R for a dialogue node that establishes that he might have wiped the gun to protect Elara or to protect himself from getting caught. 

FLAG_ELARA_AWARE_KAE_CONFESSED - This flag is fired, if the player directly uses the CONF_TAPE evidence while interrogating her, allowing Elara to know that he confessed and he might be going to Jail for a long time or potentially be sentenced to death because of it. 

FLAG_ELARA_AWARE_KAE_CRIMINAL_HISTORY - This flag is fired when player questions Elara about his criminal record E11R, establishing that she's aware of his criminal profile and also establishing that by having a criminal record he's more likely to be the culprit from certain crimes around that area, making it more easily later on to convince her that he's a Criminal and a Liar.

FLAG_KAE_SHOT_BULLET - This flag is fired when the player present a reasonable enough case that makes Kae the possible shooter that killed Arthur. 

FLAG_ELARA_SHOT_BULLET - This flag is fired when the player present a reasonable enough case that makes Elara the possible shooter that killed Arthur. 

FLAG_ELARA_GUN_REACTION - This flag is fired the first time Elara hears that Kae owned a gun with the player having to complete the "CHAIN_ELARA_GUN", and establishing that with her reaction, she might not have known that Kae had a gun. 

FLAG_ARTHUR_PRIOR_TARGET - This flag is fired when the player, directly confronts with the idea that since either "FLAG_KAE_KNEW_ARTHUR" or "FLAG_ELARA_KNEW_ARTHUR", that the murder was premeditated. 

FLAG_ELARA_BLACKOUT - This flag is fired when the player is able to establish that Elara was completely blacked out and impaired when Arthur was killed. 

FLAG_ELARA_SLEEPWALKING - This flag is fired, when the player unlocked N1, previously established "FLAG_ELARA_BLACKOUT" AND "FLAG_ELARA_DREAM" and after establishing that the player confronts Elara using with N1 report, getting her to admit that she had these kinds of sleepwalking episodes when she was a kid and that they had stopped. 

FLAG_ELARA_MOON_ADDICTION - This flag is fired when the player is able to establish that Elara has a Moon drug addiction. 

FLAG_KAE_MOON_ADDICTION - This flag is fired when the player is able to establish that Kae has a Moon drug addiction. 

FLAG_KAE_MOON_HISTORY - This flag is fired when the player is able to get Kae to talk more about his experience using the Moon drug, requiring "FLAG_KAE_MOON_ADDICTION" to have been previously fired.

FLAG_ELARA_DREAM - This flag is fired when the player is able to get Elara to talk about her dream during that night requiring "FLAG_ELARA_BLACKOUT" OR "FLAG_ELARA_MOON_ADDICTION" to have been fired.

FLAG_ELARA_HEIGHT_MATCH - This flag is fired, when the player is able to theorize the possibility that Elara could be a match to the E16R report that mentions the downwards angle of the shot, establishing that Arthur could have either fallen when the shot was fired, or on his knees like an execution. Requiring to have been previously fired "FLAG_BULLET_SHOT_FROM_GUN"

FLAG_KAE_HEIGHT_MATCH - This flag is fired, when the player is able to theorize the possibility that Kae could be a match to the E16R report that mentions the downwards angle of the shot that fits the height established in his Arrest report.  Requiring to have been previously fired "FLAG_BULLET_SHOT_FROM_GUN".

FLAG_ELARA_NOT_USING_MEDICATION - This flag is fired when the player confronts Elara, why Elara isn't taking her medication. 

FLAG_KAE_MEDICATION_DEFLECTION - This is flag is fired when the player inquiries Kae with "FLAG_ELARA_NOT_USING_MEDICATION", establishing that he dismisses the guilt of allowing Elara to leave her medication, by providing his own philosophical view on it. 

FLAG_HOODIE_OWNERSHIP - This is an important flag, that establishes that while the Hoodie belong and is worn mostly by Kae, Elara uses it as well to sleep or around the house. 

FLAG_TWO_SHAPES_THEORY - This flag is fired when the player establishes the presence of two people by using E14R evidence.

FLAG_KAE_KILLER_THEORY - This flag is fired when the player begins to establish the theory that Kae was Arthur's killer.

FLAG_ELARA_PRESENCE - This flag is fired when the player successfully provides enough evidence to establish that Elara was physically present in the crime scene that night.  

FLAG_KAE_PRESENCE - This flag is fired when the player successfully provides enough evidence to establish that Kae was physically present in the crime scene that night.  

FLAG_ELARA_BAREFOOT_1 - This flag is fired when the player establishes by presenting that Elara could be a match to what the witness E8R saw the night of the murder. 

FLAG_ELARA_BAREFOOT_2 - This flag is fired when the player is able to establish using even more evidence that Elara was outside that night. 

FLAG_KAE_CRIMINAL - This flag is fired when the player has made a good enough case that proves he was robbing people in that Area. 

FLAG_KAE_CONFESSION - This flag is fired when the player has created enough pressure, by either making a solid case against Elara or against him directly, getting him to make a confession stating that he was the one that killed Arthur that night, and giving a reasonable enough motive. While also establishing that he had a debt to Rico.

FLAG_KAE_CONFESSION_2 - This flag is fired if additionally the player presents evidence that try to expose his confession's inconsistencies, leading to him presenting an additional explanation to what happened, from this point the player believes him or not, but he just simply stops answering to player's questions. 

FLAG_ELARA_RESENTFUL - This flag is fired if the player has presented enough evidence to Elara that expose her to the truth that Kae lied and went back to his criminal tendencies. This flag will basically set if Elara is willing to believe Kae was actually the murderer, leading her to be resentful of Kae in the final resolution of the game. 

FLAG_KAE_PRESSURED - This flag is fired when the player has presented enough incriminating evidence that proves either he's the murderer or that Elara is the murderer, this will lead to the next evidence that the player asks him about triggering the Chain where he confesses to the whole thing.  

FLAG_KAE_DEFENSE_BROKEN - Represents the narrative turning point where Kae's defensive posture and protective alibis shatter under overwhelming physical or forensic pressure, breaking his composure and forcing him toward full confession.

FLAG_BULLET_SHOT_FROM_GUN_CONFRONTATION - A specialized confrontation flag fired alongside `FLAG_BULLET_SHOT_FROM_GUN` when directly confronting Kae with ballistics proof that Arthur was killed by his weapon

FLAG_ELARA_GUN_REACTION_CONFRONTATION - Fired when confronting Elara with both the existence of Kae's concealed Taurus revolver and the ballistics report linking it to Arthur's death, triggering her narrative realization and reaction

FLAG_ELARA_GUN_REACTION_INQUIRY - Fired during the initial inquiry branch when Elara first discovers that Kae kept a hidden revolver under their bedroom floorboards (`E1R`)

FLAG_SHOWN_GUN_KAE - Fired when the player presents or confronts Kae with the recovered 9mm Taurus revolver (`E1R`) during interrogation. It serves as a required prerequisite node flag to unlock deeper confrontational branches regarding the ballistics match, height trajectory, and bullet evidence (`E2R`).

FLAG_KAE_ELARA_ESCALATION - Fired when interrogating Kae about his domestic dynamic with Elara on the night of the murder. It registers that the player has exposed escalating arguments, financial strain, or emotional tension between Kae and Elara prior to Arthur's death.

FLAG_KAE_VOUCH_BROKEN - Fired when the player presents evidence contradicting Kae's claim that Elara can vouch for him being home on the couch all night (or vice versa), establishing that their mutual vouch and alibi are completely dismantled.

FLAG_ELARA_AWARE_KAE_FALSE_ALIBI - Description: Fired when the player confronts Elara with proof that Kae fabricated a false story regarding her work schedule or whereabouts (e.g., contrasting Greenmarket shift logs `E23R` with `E19R`), revealing to Elara that Kae lied about that night.

FLAG_ELARA_DOUBTS_KAE - Fired when the player presents sufficient evidence exposing Kae's lies, hidden revolver, or criminal past to Elara, causing her to lose confidence in Kae and begin openly doubting his innocence.

FLAG_KAE_ALIBI_GIVEN - Fired when Kae first provides his baseline alibi during interrogation (claiming he was on the couch watching TV all night while Elara slept), establishing his official statement before the player can break it.

FLAG_E4-TRACE_ACQUIRED - Tracks that the player has acquired the `E4-TRACE` forensic report (matching Grant Alley runoff and asphalt binder directly to Elara's foot wounds), unlocking dialogue branches to confront either suspect with physical proof placing Elara at the crime scene.