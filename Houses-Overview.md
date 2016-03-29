# The Twelve Houses

This page summarizes the campaigns for each of the twelve houses at a high level, including the flavor of tasks they will be working on (simulation, analytical modeling, feature extraction and learning, etc.), the real-world subject area which inspired the campaign, the relative level of difficulty/abstraction for the campaign, and so forth. These descriptors might be useful in informing the assignment of students to houses.
or
## House Cadon

__Plot summary.__ The members of House Cadon are master inventors and engineers. They have used magic to construct some of the greatest accomplishments of humanity, including the sentient constructs known as Forgelings, the elemental train known as Zephyr (in collaboration with House Oraite), and the air ships that dot the skies of Caeros (working with House Larenthil).

Having seen the devastation wrought by the aberrants, House Cadon has decided that it is useless to fight against them. Rather, they aspire to escape to the skies -- Cadon secretly plans to build a floating platform that is capable of supporting part of the city, taking to the air to avoid the invasion. However, due to limitations in the size of this platform, only the small section of the city containing their headquarters will be safe.

__Real-world subject.__ Finite-element analysis. Students will investigate different ways of designing their floating platforms, but due to time constraints, they cannot physically build them all. Instead, they will simulate the designs using real-world principles from the fields of physics, mechanical engineering, and solid mechanics. In particular, students will create models using the SfePy library and extract predictions that inform their in-game decisions.

__Campaign type.__ Studying properties of an analytical model. Students will get a brief overview of the partial differential equations which are "under the hood" in their simulations, and spend most of their time examining the predictions of these models.

__Roleplaying theme.__ Income inequality. Parleys and ultimatums will investigate questions about the distribution of resources in society, and whether they are self-perpetuating. Cadon is the most well-equipped of the houses and here focuses its energy on saving itself at the expense of the masses -- is this moral?

__Side quest.__ Todo.

## House Donric

__Plot summary.__ House Donric is full of soldiers and bodyguards, and they are the only faction in Caeros allowed to maintain a standing army. As such, they intend to take the fight to the aberrants and end the invasion by force.

Although it is forbidden to create intelligent Forgelings to use as weapons of war, House Donric has been investigating the use of non-sentient constructs as sentries and shock troops in the effort against the aberrants. However, these constructs need to be trained in order to be maximally effective in battle.

__Real-world subject.__ AI, reinforcement learning, and policy design. Students will study different ways to program their sentries to behave in battle, run simulations, and collect data on the results. Under the hood, this runs on a custom combat simulation script based on the d20 system.

__Campaign type.__ Simulating dynamical systems. Students run different realizations of a mathematical system with well-defined rules in order to make inferences.

__Roleplaying theme.__ The nature of intelligence. Although forbidden from creating sentient soldiers, students imbue these constructs with a limited form of intelligence by programming them to recognize different combat situations and respond accordingly. Where does the line between artificial intelligence and real intelligence lie?

__Side quest.__ Todo

## House Ghammara 

__Plot summary.__ House Ghammara bears the Mark of Hospitality, and they license inns and restaurants throughout Caeros. They also operate a series of enclaves which are politically neutral and can offer sanctuary to refugees, for those that can afford it.

In this campaign, House Ghammara wishes to escape the invading aberrants by bodily escaping to the dream world of Kal Dorn. To figure out how to do this, they create magical probes which hitch a ride with guests in Ghammara inns, traveling to Kal Dorn nightly and sending their images back. 

__Real-world subject.__ Computer vision. Students use the scikit-image library in Python to learn basic techniques of image processing in order to analyze these dream images.

__Campaign type.__ Feature extraction and learning. The crux of the campaign involves thinking of different features that can be extracted from images and designing a classification rule from these features.

__Roleplaying theme.__ The philosophy of mortality. To escape to the dream world, students learn, their characters will have to give up their physical forms and live on as passive observers inside other beings. Is this worthwhile to escape death?

__Side quest__. Todo

## House Jeordo.  

__Plot summary.__ House Jeordo is the main source of magical healing services in Caeros -- they have ended many a plague, healed many a life-threatening wound, and assisted at many difficult births. But House Jeordo is not charitable by any means, and their steep rates have drawn considerable resentment.

In our campaign, the healers plan to create microscopic constructs that can heal humans using these same principles of magical healing. Such constructs, House Jeordo argues, could be injected into the bodies of soldiers and heal them continuously in combat, giving them the edge needed to defeat the aberrants.

__Real-world subject.__ Swarm intelligence. Students investigate the artificial intelligence and collective behavior, implementing simplified versions of standard algorithms like ant colony optimization.

__Campaign type.__ Simulating dynamical systems. To determine how their healing constructs should behave, students simulate their healing efficacy using a mathematical model with well-defined rules. As in other campaigns which focus on simulation, students run multiple realizations and collect data on the results.

__Roleplaing theme.__ Bioethics and human enhancement. If a human augments his body with some artificial components, is he really still human? What if they affect his brain and thoughts? Where is the line between augmented human and machine?

__Side quest.__ Todo

## House Kjaldar

__Plot summary.__ House Kjaldar is the banker of choice for the wealthy and powerful - including national governments and other Marked Houses. Bearers of the Mark of Warding, the members of this house have unparalleled expertise in constructing vaults, fortresses, and strongholds. The financial empire of House Kjaldar stretches across Caeros, and its influence ensures that the house has a say in any major undertaking that requires great wealth.

In this campaign, those of House Kjaldar learn of a rogue, nihilist organization that embraces oblivion and hence seeks to undermine our efforts at fighting the invading aberrants. To detect and stop these dissidents, House Kjaldar seeks to use its experience with magical sensors and observation (previously limited to guarding vaults) to create a surveillance network of the entire capitol city, spying on all of its citizens.

__Real-world subject.__ Optimal sensor theory and the art gallery problem. Students tackle a few classical problems from applied mathematics and computational geometry which relate to the placement of sensors subject to constraints.

__Campaign type.__ Simulating dynamical systems. To decide how their sensors should be arranged, House Kjaldar simulates the results of various placement schemes using a simplified mathematical model and then interprets the result.

__Roleplaying theme.__ The ethics of surveillance. House Kjaldar is a thinly-veiled analogy for the NSA, and students confront the question of whether it is moral to spy on innocent citizens in the hopes of catching wrongdoers.

__Side quest.__ Todo.

## House Larenthil 

__Plot summary.__ The Larenthils are masters of sea and sky, using the Mark of Storm to control the weather and operate elemental airships. They have vowed to use their control of the weather only for agricultural purposes, never military; thus they have ended many a drought, earning the approval of farmers across Caeros, but turned down every general's request for punishing snow to halt troops' advance.

In our campaign, House Larenthil considers breaking this vow. By pushing their control of the weather to its limits, they can create a permanent blizzard which will freeze the surface of Caeros solid and stop the invading aberrants in their tracks. This comes at a terrible cost, however, as humans will need to forever change their way of life to adapt to such a barren wasteland.

__Real-world subject.__ Meteorology and computational fluid dynamics. Students use the scipy library to solve simple cases of the Navier-Stokes equation, the governing rule of all atmospheric simulations. Using these results, they study the results of different magical interventions to learn how they can change the course of the weather dramatically.

__Campaign type.__ Studying properties of an analytical model. Most of the House Larenthil tasks boil down to extracting predictions from the Navier-Stokes equation, a well-studied analytical model.

__Roleplaying theme.__ Environmentalism. What is our duty to the earth and to other species? If we can save other forms of life, even at great cost to ourselves, are we obligated to?

__Side quest.__ Todo.

## House Micaeli. 

__Plot summary.__ Nothing escapes the notice of House Micaeli, whose members bear the Mark of Detection and are master investigators, researchers, and spy catchers. Throughout history, they have been hired as bodyguards for those fearing conspiracy, private detectives by those seeking answers, and interrogators by those with tight-lipped captives.

In our plot, House Micaeli wants to learn the truth about the aberrant invaders. Micaeli has a well-developed system for analyzing spoken communication, which they have typically applied to tell if people are lying. But now they seek to apply this system to the guttural shrieks and roars of the aberrants -- are these creatures intelligent and trying to communicate with us, or are they truly mindless devourers?

__Real-world subject.__ Signal processing. Students use the scipy library to analyze audio data recorded from the aberrants, such as their pitch and time variation.

__Campaign type.__ Feature extraction and learning. The main encounter of this quest involves deciding which features are informative and hence should be extracted from aberrant audio, and then using these features to predict the meaning of the sounds.

__Roleplaying theme.__ The nature of biases and xenophobia. Why do we instinctively recoil from creatures that are very different from ourselves? What can we learn from trying to understand the other?

__Side quest.__ Todo.

## House Oraite

__Plot summary.__ Oraite carries the Mark of Passage and dominate the business of travel, operating the massive magical train called Zephyr which travels across Caeros. As such, House Oraite has become very wealthy from transporting goods and people from one corner of the continent to another; they have single-handedly kept the lines of trade flowing for over 2,000 years.

Now, House Oraite wishes to take the act of transportation to its logical conclusion: they secretly plan to develop a magical means of teleportation. This, they reason, would give humanity an incalculable advantage in the war against the aberrants, as our soldiers could maneuver freely about the battlefield and flank the enemy indiscriminately. But it would also make House Oraite indispensable and the *de facto* rulers of the civilized races.

__Real-world subject__. To be decided. I would like to make this quest an introduction to classical information theory, followed by a brief tour of quantum information using the Python library [QuTip](http://qutip.org/tutorials.html). These principles underlie the real phenomenon of quantum teleportation, an active research area in physics. However, this subject is highly abstract and may be inappropriate for students who are still learning computer science fundamentals.

__Campaign type__. To be decided, likely experimental.

__Roleplaying theme__. The philosophy of teleportation. If a machine copies all of the information in the particles that make up your body to another location, is the person in that new location *you*? Or has the machine killed you and created a clone somewhere else?

__Side quest.__ Todo.

## House Phaelanmyr

__Plot summary.__ To most of Caeros, House Phaelanmyr is the house of entertainment: they operate many theaters and art houses, and are the patrons of countless bards and artists. All who have gone to see a play have benefited from the works of House Phaelanmyr. But just as a play deceives and presents a false reality, this House has a second face: they are the house of espionage, of secrets, and of conspiracy. The members of House Phaelanmyr are experts at sneaking into guarded locations, gathering intelligence, and escaping without a trace.

This campaign is slightly unlike those of the other houses. Phaelanmyr does not have a plan to stop the aberrant invasion directly; rather, it focuses its efforts on espionage, tracking the movements and plots of other Marked Houses and influential groups. By finding out what they know and intend to do, House Phaelanmyr hopes to know whose side it should be on when the dust settles.

__Real-world subject.__ Bayesian inference. Students use the pyMC library to draw conclusions from data gathered by House Phaelanmyr spies; the results are highly non-obvious, and give the students considerable leverage over other houses.

__Campaign type__. Atypical; mostly involves experiment, exploration, and data analysis.

__Roleplaying theme.__ The ethics of secrecy. Is it wrong to uncover someone's private information? Or is this morally neutral, and it is only what one does with secret information that determines morality? Is it okay to betray trust and reveal a secret to save lives?

__Side quest.__ Either a short quest involving cryptography (a simple exercise involving Caesar ciphers, competing against House Micaeli), or a short quest about invisibility cloaks (using the real physics of metamaterials).

## House Saryn

__Plot summary.__ Bearing the Mark of Scribing, the Saryns are masters of the written word. It is the mark of a Saryn that proves the truthfulness of a Kjaldar letter of credit, and the magical *speaking stone* of a Saryn that lets someone send a message across Caeros. Working as mediators, translators, and vessels for long distance communication, those of House Saryn have played an invaluable role in bringing people and nations together.

Secretly, however, the Saryns envy the cold logic of the Forgelings and resent that the creation of sentient constructs has been forbidden. In our plot, this house works in secret to recover the lost technology needed to create intelligent machines. They've found that the main obstacle lies in getting the machine to be able to understand natural language, and thus the Saryns are using their considerable experience with words to impart verbal understanding to the inanimate.

__Real-world subject__. Sentiment analysis. Students use the natural language toolkit (nltk) in Python, which allows them to analyze text documents and extract insights about the meaning.

__Campaign type__. Feature extraction and learning. Students will spend most of their time thinking of how to produce useful features of text samples that are indicative of the content.

__Roleplaying theme__. The singularity. Students find that House Saryn wishes to create intelligent constructs so that humans can implant their consciousness into these vessels. Would the resulting beings still be human in any meaningful way?

__Side quest__. Todo.

## House Thagash. 

__Plot summary__. The youngest house, Thagash consists of reckless prospectors and bounty hunters who use the Mark of Finding to locate deposits of Eldershards and dangerous criminals alike. Although many powerful factions in Caeros rely upon their ability to retrieve these previous gems, Thagash has made many enemies, including Houses Cadon and Donric.

In our campaign, House Thagash seeks the ultimate bounty: to find the location of the underground hive of the aberrants. To do so will test the limits of the Mark of Finding, which House Thagash has thus far used only to probe for Eldershards that are buried in relatively shallow soil. In contrast, to search within the realm of Droam, they will need to measure miles beneath the surface.

__Real-world subject__. Petroleum engineering. Despite the seeming dullness of the subject, a great deal of applied mathematics has gone into the detection of underground deposits of crude oil and modeling of reservoir properties; similar techniques can be applied by the students in House Thagash to search Droam. Due to my hopeless naïveté in this area, I will be relying heavily upon the textbook by (Iske and Randen)[http://www.amazon.com/Mathematical-Hydrocarbon-Exploration-Production-Mathematics/dp/3540225366].

__Roleplaying theme.__ As with House Larenthil, this campaign will investigate environmentalism. What duty do we have to conserve natural resources (such as Eldershards, in this case), even in the face of extreme need?

__Side quest.__ Todo. 

## House Vernalis. 

__Plot summary__. Those of House Vernalis bear the Mark of Handling, which gives them a bond to natural creatures. The most significant business of the house is the breeding and sale of animals. Through use of the mark and eldritch magic, House Vernalis has developed the art of magebreeding -- weaving magic into natural bloodlines, binding new strengths into mundane creatures. 

In our plot, House Vernalis seeks to slow or stop the invasion of aberrants by breeding an entirely new species of magic-enhanced predators. These predators, House Vernalis hopes, will eliminate the aberrant invaders but leave humans and their livestock untouched. 

__Real-world subject__. Population dynamics. Students will study systems of differential equations, such as the Lotka-Volterra equations, to predict how their interventions will affect the population of invading aberrants in the game world.

__Campaign type__. Studying properties of an analytical model. Students will mostly extract predictions from mathematical models in the form of systems of differential equations, and use this to make in-game decisions.

__Roleplaying theme__. Bioethics. Is it morally permissible to breed a new and entirely different species to achieve a selfish end?

__Side quest__. Todo.

## House Allegiances

This sections documents the alliances and rivalries between houses, as it exists at the beginning of the Eldritch game session.
* House Saryn is in conflict with House Phaelanmyr, because Phaelanmyr's shadowy arm of espionage directly works against Saryn's goal of open communication and transparency.
* House Micaeli is in conflict with House Phaelanmyr, because Micaeli investigators and spy catchers make a point of extracting secrets from the Phaelanmyr.
* House Oraite is in conflict with House Larenthil, because Zephyr and the air ships compete for demand in transporting goods across Caeros.
* House Donric is in conflict with House Cadon, since the forgelings built by House Cadon took business away from House Donric during the Last War.
* House Donric is in conflict with House Thagash, since Thagash's bounty hunters take business away from House Donric's mercenaries.
* House Donric is allied with House Vernalis, since Vernalis breeds all of the steeds and warhorses for their Blade Guild.
* House Donric is allied with House Jeordo, since Donric often calls upon Jeordo healers to patch up its soldiers.
* House Jeordo is in conflict with House Vernalis, since Vernalis grows some magical plants that can be used as healing remedies, providing competition for Jeordo healers.
* House Thagash is allied with House Kjaldar, since Thagash is primarily responsible for locating the Eldershards which often end up in Kjaldar vaults.
* House Thagash is in a complicated relationship with House Cadon. On one hand, House Thagash is the youngest of the Marked Houses and wants to take the eldest house down a notch, leading them to make antagonistic moves against Cadon. But House Cadon cannot return the aggression because they are too reliant upon Eldershards for their magical creations.
* House Cadon is allied with House Larenthil, due to their collaboration in designing the air ships.
* House Cadon is allied with House Oraite, due to their collaboration in building Zephr.
* House Phaelanmyr is allied with House Ghammara, because Phaelanmyr performers often work in Ghammara inns and hostels.
* House Saryn is allied with House Oraite, because Saryn often uses Zephyr to transport messages and diplomats.
* House Saryn is allied with House Larenthil, because Saryn often uses airships to transport messages and diplomats.
* House Vernalis is in conflict with House Saryn, since Vernalis breeds carrier birds that can transport messages, providing competition for Saryn's messengers and sending stones.