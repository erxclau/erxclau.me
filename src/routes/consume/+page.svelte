<script lang="ts">
	import { TemporalDate, TemporalPartialDate } from '#lib/temporal.js';
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import { onMount } from 'svelte';

	const data: Array<Lists> = [
		{
			category: 'Theater',
			lists: [
				{
					date: 2026,
					items: [
						{
							name: 'Maybe Happy Ending',
							finishDate: new TemporalDate(2026, 7, 19),
							notes: 'At Belasco Theater with Albon, Irena and Tiffany',
							thoughts: `I loved the set design. The shrinking and expanding
							viewport was so fun. I particularly liked the reveal during the
							firefly scene with all of the instrumentalists. I did cry at the
							flashback visuals when Junseo accessed Oliver’s memories of James,
							partly because the older lady sitting to my left started sobbing.
							The jazz soundtrack was very much up my alley and I enjoyed Gil
							Brentley’s periodic incorporation. There’s no way that red 
							umbrella could handle two. Jenny’s shoulder definitely got wet.
							Also, vinyl should not be stored horizontally!`,
							highlight: true
						},
						{
							name: 'Chess',
							finishDate: new TemporalDate(2026, 6, 16),
							notes: 'At Imperial Theatre',
							thoughts: `I was influenced to watch after reading a New York 
							Times article about the show closing down after Lea Michele’s 
							departure, even though I don’t particularly know her work. I 
							generally enjoyed the colors and lighting. I unfortunately could 
							not make out the lyrics to some of the musical numbers, especially
							the ones with backing instrumentation or vocals. I could still 
							follow the plot, but feel I missed out on much of the character 
							development and mindsets. They were nonetheless bangers. I enjoyed
							the fourth wall moments from the narrator. I was disappointed the
							players did not sit down to play at a real chess board, though I 
							did appreciate the historical context the play provided about the
							Cold War and chess’s part in it. I can’t say I’m a chess historian
							but I could definitely pick up on Freddie Trumper’s Bobby Fischer 
							inspiration. I’m glad for Florence Vassy’s inclusion though much 
							of her story is still told in how she relates and serves the men 
							around her.`
						},
						{
							name: 'A Streetcar Named Desire',
							finishDate: new TemporalDate(2026, 5, 3),
							notes: 'At Dupont Underground',
							thoughts: `This was quite an experience. I knew nothing of the
							play before and had not been to the venue before. I did not expect
							the performance and space to be so minimal. The performers were
							really strong. Despite the elongated space and strange acoustics, 
							I was able to hear everyone for the most part. Stanley did an
							incredible job projecting, given his booming presence. The minimal
							set was confusing at times. I had a hard time sometimes knowing
							where the characters were and how they were interacting with the
							environment. The small ensemble also made it hard to distinguish
							if and when a performer was acting out separate characters. The
							use of light was dramatic and even haunting at times. I suppose
							the play was meant to take place in the early 20th century but
							the dress and lack of setting made the story feel more 
							contemporary, even though the thought of a streetcar and some of
							the language still felt antique. Blanche is quite the tragic
							character. She’d lost her family and even lost Stella figuratively
							to Stanley. How sad to try to start a new life but be rejected for
							all of the skeletons you are trying to move past. I think a 
							similar theme to The Drama: that Mitch and Blanche wanted to get
							married but not after learning of Blanche’s past.`,
							highlight: true
						},
						{
							name: 'Chinese Republicans',
							finishDate: new TemporalDate(2026, 3, 13),
							notes: 'At Laura Pels Theatre',
							thoughts: `Each of the main characters had at least one powerful performance or moment in the play. 
							To me, the humor felt trite, shocking and cruel in an overtly forced manner. The themes around generational 
							divide, immigration, language and corporate politics were familiar but underdeveloped.`
						},
						{
							name: 'Hamilton',
							finishDate: new TemporalDate(2026, 1, 15),
							thoughts: `
							Ever since my seventh grade history teacher showed me Lin-Manuel Miranda performing Alexander Hamilton at 
							the White House Poetry Jam, I’ve wanted to be in the room where it happens. Hamilton was my introduction to rap music.
							Daveed Digg’s apperance in the original cast led me to explore his experimental work in clipping. 
							Lin’s nods to Biggie and Mobb Deep gave me starting points for rap from the 1990s. While I did play trumpet and guitar in middle school, 
							I had not deeply listened to or appreciated music before Hamilton. The show itself was wonderful. I was initially uncertain. 
							Having listened to the original cast recording countless times in the past decade, I had certain expectations about the annunciations and voices. 
							I was able to enjoy the show after letting go of those expectations. I appreciated the more conversational, awkward and whimsical
							moments that were not particularly conveyed in the original recording. I loved how versatile the rotating floor was.
							I cried through much of the second half.`,
							notes: 'At Richard Rodgers Theater with Irena',
							highlight: true
						}
					]
				},
				{
					date: 2025,
					items: [
						{
							name: 'Death Becomes Her',
							finishDate: new TemporalDate(2025, 11, 22),
							thoughts:
								'A funny, self-aware musical about living forever. Colorful, abundant, physically impressive.',
							notes: 'At Lunt-Fontanne Theatre with Sophia'
						}
					]
				}
			]
		},
		{
			category: 'Books',
			lists: [
				{
					date: 'Current',
					items: []
				},
				{
					date: 2026,
					items: [
						{
							name: 'The Power Broker',
							authors: ['Robert Caro'],
							startDate: new TemporalPartialDate(2026, 1),
							finishDate: new TemporalDate(2026, 12, 28),
							notes: 'Gift from Irena',
							highlight: true
						},
						{
							name: 'Taiwan Travelogue',
							authors: ['Yáng Shuāng-Zǐ', 'Lin King'],
							startDate: new TemporalDate(2026, 9, 12),
							finishDate: new TemporalDate(2026, 9, 23),
							notes: 'From Lost City Books; for Ellē’s book club',
							thoughts: `Aoyama wants a more authentic appreciation for Taiwan
							by living a “normal“ life, not simply hopping from one tourism
							attraction to the next. Yet, eating all the food she does, much
							of it prepared either logistically or literally by Chi-chan, is 
							surely not “normal.” She is still being fed a version of Taiwan.
							She lives through consumption, a more subtle extraction of the
							colony. I was not a huge fan of the seemingly redundant food
							descriptions, but I understand the necessity in filling out 
							the duo’s relationship. The mix of Mandarin, Japanese, Hokkien
							and Wade—Giles was incredibly confusing to me, though I can 
							understand why the translator wanted to situate the text that way.
							It was all vaguely familiar but out of reach. I like the use of X
							in place for unknown speech. Chi-chan is the only reason Aoyama
							knows what’s happening around her, a form of labor that is only
							really revealed to the reader when she is not around and Aoyama
							can only hear X. Shoutout Fuzhou.`
						},
						{
							name: 'Perfection',
							authors: ['Vincenzo Latronico', 'Sophie Hughes'],
							startDate: new TemporalDate(2026, 9, 5),
							finishDate: new TemporalDate(2026, 9, 7),
							notes: 'From Kramers; recommended by Yaru',
							highlight: true,
							thoughts: `<div>I’d spend most of my days underneath the Kosciuszko
							 (kah-see-AAHS-koh) Street station. My parents ran a Chinese
							 restaurant on the Bushwick side of Broadway. Across the street,
							 within Bed-Stuy, there’s a laundromat I played arcade games in, a
							 Little Caesar’s we used to order 5 dollar sausage and pepperoni 
							 pizzas from. It’s boarded up now, in the process of being
							 <a target="_blank" href="https://newyorkyimby.com/2026/04/permits-filed-for-1150-broadway-in-bed-stuy-brooklyn.html">redeveloped</a> 
							 into a 99-unit residential building. Of course, the city needs 
							 more housing stock. Limited housing is how natives get pushed out. 
							 I don’t resist the change, but feel I’d taken institutions, 
							 characters for granted, that I should not spend so much time away 
							 while what is still there is still there. All the while, I gentrify 
							 another neighborhood. They call it a transient city, but there’s 
							 more to the District than fleeting new-grad stints.</div>
							 <div>I loved the pace of the narrative. The prose seamlessly 
							 shifted between elaborate lists describing Anna and Tom’s lives, 
							 to more contemplative passages reflecting on those sequences. I 
							 have a romantic yearning to return to the days of the Internet 
							 before social media, even though I was too young to actually 
							 experience any of it. A simpler, more naïve time. There’s
							 much about anxiety throughout, of what Anna and Tom ought to do. 
							 Yes, prominently about work, place, but also of sex and activism. 
							 Belonging, more generally. Anna and Tom ultimately went back to a 
							 vanilla sex life and “activism” from a distance. A journey to 
							 distant lands is required to truly find home. I am still on one,
							 lost at sea, searching for perfection. The ending is a bit
							 unfortunate, that Anna and Tom can only take the weight off their
							 shoulders after others’ reviews, not an internal satisfaction.
							 Did they find perfection? Are they still chasing as they were
							 all those years ago when they fled to Berlin?
							 </div>`
						},
						{
							name: 'Interior Chinatown',
							authors: ['Charles Yu'],
							startDate: new TemporalDate(2026, 7, 26),
							finishDate: new TemporalDate(2026, 8, 1),
							notes: 'Gift from Irena',
							thoughts: `A bit over the top and takes some suspension of 
							disbelief, perhaps as a television show or film is meant to be. At
							times  (purposefully?) confusing as to when characters are playing 
							characters or are themselves. Aren’t we all caricatures? I think
							it’d probably feel more cohesive on screen. Great courthouse 
							ending.`
						},
						{
							name: 'The Topeka School',
							authors: ['Ben Lerner'],
							startDate: new TemporalDate(2026, 4, 17),
							finishDate: new TemporalDate(2026, 6, 28),
							notes: 'Gift from Sharon',
							thoughts: `I enjoyed Lerner’s style, at least in how he constructs
							sentences. The switching perspectives and time periods kept me on 
							my toes. Admittedly, this was a bit of a shallow reading from my 
							part. I found myself at times confused about who was being 
							narrated. Many names to keep track of for my distracted mind over
							the course of two months! I do think the switching makes sense 
							thematically, as we try to tie together how Adam’s parents’s
							past and current lives influence his, and vice versa, along with
							all of the other minor characters. Lerner gives some good nuance 
							on what it’s like to grow up as a boy in modern America. The 
							struggle with conformity presents itself in many ways: spreading
							as a niche skill to win or gain favor in debate tournaments, 
							masquerading as rappers in white America, feigning acceptance for
							outcasts. There’s more for me to untangle about the significance 
							of the story being written in the Trump era, and of New York City.`
						},
						{
							name: 'The Brothers Karamazov',
							authors: ['Fyodor Dostoevsky', 'Constance Garnett', 'Edmund Fuller'],
							startDate: new TemporalDate(2026, 3, 14),
							finishDate: new TemporalDate(2026, 5, 19),
							thoughts: `I did not fully comprehend that I got an abridged 
							version. It was still plenty long. I enjoyed The Grand Inquisitor
							chapter, in particular a passage that reminded me of Ursula K. Le
							Guin’s utilitarian short story about Omelas. Dostoevsky had
							originally explored the idea in a more Christian framework which I
							had not considered in Le Guin’s work. As one might expect of the
							time period, the story is quite romantic, passionate, dramatic.
							Yet there are themes that persist to contemporary life as well: 
							the loss of religious institutions, free will, fatherhood, 
							socialism, Russia’s resistance to western European influences. 
							The best and most complex parts of the novel come from the 
							monologues and dialogues about these large ideas. I do think it’d 
							be worthwhile to read a full unabridged version at some point.`,
							notes: 'From Arlington Public Library'
						},
						{
							name: 'Project Hail Mary',
							authors: ['Andy Weir'],
							startDate: new TemporalDate(2026, 4, 1),
							finishDate: new TemporalDate(2026, 4, 11),
							notes: 'From Kramers',
							thoughts: `The science concepts are approachable, though I did skim over some of the calculation and math text.
							The beginning of the novel was very slow. I think Weir tries to establish a humorous tone but this generally did 
							not work for me. There are what I thought to be strange, eye-rolling commentary and writing from Weir on gender and race.
							That said, it was overall a pleasant read. I generally preferred the Dr. Grace and Rocky writing over the flashbacks. 
							I think the Stratt character is too cold, argumentative, antisocial. Sacrifice is necessary in times of crisis but we 
							mustn’t backslide on basic freedoms and decency.`
						},
						{
							name: 'The Committed',
							authors: ['Viet Thanh Nguyen'],
							startDate: new TemporalDate(2026, 2, 22),
							finishDate: new TemporalDate(2026, 4, 1),
							thoughts: `I enjoyed how Nguyen played with text font and size throughout the novel.`,
							notes: 'From Kramers'
						},
						{
							name: 'The Thing Around Your Neck',
							authors: ['Chimamanda Ngozi Adichie'],
							notes: 'From Freebird Books',
							finishDate: new TemporalDate(2026, 2, 13),
							thoughts: `Beautifully written short stories about modern tension between American and Nigerian conceptions of marriage, religion, gender and status.`
						},
						{
							name: 'Tomorrow, and Tomorrow, and Tomorrow',
							authors: ['Gabrielle Zevin'],
							thoughts: `I felt that Zevin touched on a couple of political topics (gun violence, LGBTQ rights) but did not explore them in much depth. 
							I think the writing itself was fine, but explaining things like what an NPC is felt pedantic. Perhaps gamers (or people who are at least
							somewhat familiar with gaming culture) are not the target audience. In what seems like a story meant to be about how people change over time,
							Sam and Sadie did not grow very much as individuals or together. They learn to forgive each other (over and over again). But what else?
							Maybe I am missing something.`,
							notes: 'From Kramers; recommended by Sophia',
							startDate: new TemporalDate(2026, 1, 8),
							finishDate: new TemporalDate(2026, 1, 11)
						},
						{
							name: 'The Sympathizer',
							authors: ['Viet Thanh Nguyen'],
							finishDate: new TemporalDate(2026, 1, 8),
							thoughts: `Nguyen explores many facets of storytelling, perspective and duality in his novel. 
							The story is told first (and mostly) through the narrator’s written confessions, then through 
							first and third person reprecussions of how the confessions were written to omit certain details
							or forgotten memories. How should one narrate their own life, or live at all, when they have 
							sympathies to so many thoughts or people? What does it mean to live and breathe in the institutions
							one wants to revolutionize, to complete a mission at the expense of your kin? Is all at expense
							for the revolution? If so, what is left afterwards? The novel expanded my limited understanding 
							of the war from a non-military, non-American perpsective. Yes, I had been familiar with
							at least some of the atrocities the United States military committed in Vietnam, Laos and Cambodia.
							Nguyen told a horrifying story of the war and its aftermath in an intimate and critical manner that
							implicated not just American soldiers but American media, the French, the West more generally as well
							as the Vietnamese people themselves. The narrator is (or narrators are) left in an uncertain state by 
							the end of the novel, literally drifting through the water and open to a new beginning. 
							I am quite excited to read the sequel.`,
							highlight: true,
							notes: 'Gift from Dora'
						}
					]
				},
				{
					date: 2025,
					items: [
						{
							name: 'Ornamentalism',
							finishDate: new TemporalDate(2025, 12, 28),
							authors: ['Anne Anlin Cheng'],
							thoughts: `Cheng presents a thingness—personness spectrum in Asian American women through legal, satorial 
							(i.e., fashion or style), culinary and technological lenses. The vision of the “yellow woman” stirs a particular
							image in the mind, often one ornamented in one way or another. The book is guided by analyses of various media
							including historical photos, movies, a short story and museum exhibit. While I was able to follow the movie-centered
							(Anna May Wong and Piccadilly, Ghost in the Shell, Ex Machina) and short story (Bottles of Beaujolais) analyses,
							I was not familiar with any of the original media discussed and felt I lacked the proper frame to think more
							critically about the ideas Cheng offered in those parts. The analyses of the historical photos and museum exhibits
							were easier for me to think through with the photo artifacts themselves helpfully provided inline with the text.
							While there were photos and screenshots of certain scenes discussed from the movies, I felt this insufficient to
							fully grasp the totality of the film.`,
							notes: 'From McNally Jackson'
						},
						{
							name: 'Orientalism',
							finishDate: new TemporalDate(2025, 11, 29),
							authors: ['Edward Said'],
							thoughts: `Said provides a critical lens into Orientalism by analyzing centuries of
							texts and characters. I struggled to retain all of the detail, but I did grasp the
							broad strokes of how Said characterizes the development of Orientalist ideas, 
							from “objective” European observer-scholars journeying through the Middle East to 
							Anglo-French colonizers to the “liberal” American foreign affairs apparatus. 
							It’s disturbing how malleable we (not just the West, but the East as well) have been
							to centuries-old racist and essentializing narratives — that the “Orientals” are stuck 
							in the past and need their own history written for them, that Islam is an all-controlling 
							deviant religion, that the exotic East ought to be dictated by the superior West.
							The passages relating to Marx’s defense of Indian colonization is a prime example of 
							how pervasive and mainstream Orientalist thought had became in the West. I do feel the
							sense that I had already encountered many of the overarching themes of the book 
							in academic settings or other modern pieces of cultural critique, a testament
							to the long-lasting and wide-ranging influence Said has had on discourse around Orientalism.`,
							notes: 'From Mil Mundos'
						},
						{
							name: 'LatinX',
							authors: ['Claudia Milian'],
							notes: 'From Mil Mundos',
							thoughts:
								'Milian expands upon the common linguistic and gender discourse on LatinX. She talks of “the X” as it relates to unknowability, transition and fluidity beyond gender into themes around climate and politics.'
						},
						{
							name: 'Abundance',
							authors: ['Ezra Klein', 'Derek Thompson'],
							thoughts:
								'Klein and Thompson remind us that supposedly progressive government bureaucracy can become burdensome despite good intentions. Certainly, the emphasis on housing affordability is timely.',
							notes: 'From Barnes & Noble'
						},
						{
							name: 'Everything Is Tuberculosis: The History and Persistence of Our Deadliest Infection',
							authors: ['John Green'],
							notes: 'From Barnes & Noble',
							thoughts: `In the midst of the many acute disasters we give our attention to, 
								we often forget about the chronic, persisting tragedies that play out over decades or centuries.
								Green puts tuberculosis back in focus by telling the history of the disease alongside the story of Henry Reider.
								The book serves as an advocate to Western audiences for funding tuberculosis treatment, 
								especially as the United States cut USAID programs for the disease around the time the book was released.
							`,
							highlight: true
						},
						{
							name: 'Unassimilable: An Asian Diasporic Manifesto for the 21st Century',
							authors: ['Bianca Mabute-Louie'],
							notes: 'From Bridge Street Books',
							thoughts:
								'The “Asian Diaspora” framing is compelling, but I do not completely resonate with it as someone who does not have particular attachments to the motherland with respect to language, travel or culture. I do value the narrative on how Mabute-Louie grew up in a religious community and “ethnoburb.”'
						},
						{
							name: 'The Year of Magical Thinking',
							authors: ['Joan Didion'],
							notes: 'From Strand Bookstore',
							thoughts: 'I enjoyed the fluidity of Didion’s writing.'
						},
						{
							name: 'Living in Data',
							authors: ['Jer Thorp'],
							thoughts: 'Fascinating story about the algorithmic design of the 9/11 Memorial.'
						},
						{
							name: 'Killing Rage: Ending Racism',
							authors: ['bell hooks'],
							finishDate: new TemporalPartialDate(2025, 3),
							thoughts: `In relation to Black beauty standards that I read about in The Message, 
							hooks discusses the “Black is beautiful” movement of the 1960s that rejected Eurocentric 
							beauty standards. Yet, because of robust Western programming and lasting white prejudice
							against “looking Black,” only those who looked white could climb the American social ladder.
							Black Americans who chose to straighten their hair or wear wigs said they did so out of
							personal preference, rather than an attempt to appeal to white America. The dissolution of
							radical movements during the 1960s was not limited to Black beauty. hooks contends that other
							movements, particularly ones based on economic and racial communalism, fell apart as young
							radicals realized the difficulty of living communally in a white supremacist, capitalist patriarchy.
							hooks views race through many intersections: that Black liberation is undermined by outdated
							patriarchal modes of thought where Black men will silence Black women to align closer with white men, 
							that middle class Black Americans will perpetuate caustic stereotypes and pimp Black culture to
							appeal to white American taste.`,
							notes: 'From Yu & Me Books'
						},
						{
							name: 'All About Love: New Visions',
							authors: ['bell hooks'],
							highlight: true,
							thoughts: `hooks offers a useful definition of love in romantic, familial, parental and communal contexts. 
								I carry the definition — the will to extend oneself for the purpose of nurturing one’s own or another’s spiritual growth — with me.
								The spiritual essense eludes me. But I agree with the active nature, that love is not a situation to fall into but a process to continue. 
								In the familial context, hooks argues that rearing a child should not just be the responsibility of a mother and father,
								but of an entire community of adults who can provide a breath of advice and perspectives.`,
							notes: 'From Codex Books'
						},
						{ name: 'Time Is a Mother', authors: ['Ocean Vuong'] },
						{
							name: 'The Message',
							authors: ['Ta-Nehisi Coates'],
							highlight: true,
							thoughts: `I appreciated the connective tissue that linked the essays on Africa and Palestine.
							Following the end of slavery in the United States, some white and African Americans began the
							back-to-Africa movement on the basis that white and African Americans could not coexist. Many 
							African Americans did migrate, particularly to Liberia, despite no clear history of where in 
							Africa they originated. As with many settlement projects, African Americans settling in Liberia
							was done at the expense of the native African population — African Americans necessarily took 
							land, brought Christianity, and spread a related but distinct culture. African Americans also
							brought a different beauty standard to Africa (through settlement and later global media) of 
							straight hair and lighter skin. Coates contends with this when he ponders beauty in his visit to
							Senegal. Beauty aside, the African American settlement project has narrative similarities to Zionism.
							Jews fled Europe after the Second World War to establish the new state of Israel, on Palestinian
							land. The United States is implicated in rejecting both African Americans (by promoting the black-to-Africa
							movement and centuries of systemic racism) and Jews (by rejecting Jewish refugees after the Holocaust).`
						}
					]
				},
				{
					date: 2024,
					items: [{ name: 'Anthropocene Reviewed', authors: ['John Green'], highlight: true }]
				},
				{
					date: 2023,
					items: [
						{
							name: 'The Stranger',
							authors: ['Albert Camus'],
							finishDate: new TemporalDate(2023, 4, 30)
						}
					]
				},
				{
					date: 2022,
					items: [
						{ name: 'Crying in H Mart', authors: ['Michelle Zauner'], highlight: true },
						{ name: 'Ender’s Game', authors: ['Orson Scott Card'] }
					]
				},
				{
					date: 2020,
					items: [
						{
							name: 'Princess: A True Story of Life Behind the Veil in Saudi Arabia',
							finishDate: new TemporalPartialDate(2020, 7),
							authors: ['Jean Sasson']
						},
						{
							name: 'We Should All Be Feminists',
							finishDate: new TemporalDate(2020, 6, 29),
							authors: ['Chimamanda Ngozi Adichie'],
							notes: 'Recommended by Yaru'
						}
					]
				},
				{
					date: 2019,
					items: [
						{
							name: 'Sir Gawain and the Green Knight',
							notes: 'For school'
						},
						{
							name: 'Beowulf',
							notes: 'For school'
						},
						{
							name: 'The Brief and Wondrous Life of Oscar Wao',
							authors: ['Junot Díaz'],
							notes: 'For school'
						},
						{
							name: 'Moby-Dick',
							authors: ['Herman Melville'],
							notes: 'For school'
						}
					]
				},
				{
					date: 2018,
					items: [
						{ name: 'Revolutionary Road', authors: ['Richard Yates'], notes: 'For school' },
						{
							name: 'The Great Gatsby',
							authors: ['F. Scott Fitzgerald'],
							notes: 'For school'
						},
						{
							name: 'The Unbearable Lightness of Being',
							authors: ['Milan Kundera'],
							notes: 'For school'
						},
						{ name: 'Maus', authors: ['Art Spiegelman'], notes: 'For school' },
						{ name: 'Metamorphosis', authors: ['Franz Kafka'], notes: 'For school' },
						{
							name: 'The Picture of Dorian Gray',
							authors: ['Oscar Wilde'],
							notes: 'For school'
						}
					]
				},
				{
					date: 2017,
					items: [
						{
							name: 'The Odyssey',
							authors: ['Homer'],
							notes: 'For school'
						},
						{
							name: 'Oedipus Rex',
							authors: ['Sophocles'],
							notes: 'For school'
						},
						{
							name: 'Othello',
							authors: ['William Shakespeare'],
							notes: 'For school'
						},
						{
							name: 'The Sorrows of Young Werther',
							authors: ['Johann Wolfgang von Goethe'],
							notes: 'For school'
						},
						{
							name: 'The Lost City of Z',
							authors: ['David Grann'],
							notes: 'For school'
						},
						{
							name: 'Things Fall Apart',
							authors: ['Chinua Achebe'],
							notes: 'For school'
						},
						{ name: 'Julius Caesar', authors: ['William Shakespeare'], notes: 'For school' },
						{ name: 'The Kite Runner', authors: ['Khaled Hosseini'], notes: 'For school' }
					]
				},
				{
					date: 2016,
					items: [
						{
							name: 'One Flew Over The Cuckoo’s Nest',
							authors: ['Ken Kesey'],
							notes: 'For school'
						},
						{
							name: 'The Curious Incident of the Dog in the Night-Time',
							authors: ['Mark Haddon'],
							notes: 'For school'
						},
						{
							name: 'Stitches',
							authors: ['David Small'],
							notes: 'For school'
						},
						{
							name: 'American Born Chinese',
							authors: ['Gene Luen Yang'],
							notes: 'For school'
						},
						{
							name: '1984',
							authors: ['George Orwell'],
							notes: 'For school'
						},
						{
							name: 'Frankenstein',
							authors: ['Mary Shelley'],
							notes: 'For school'
						},
						{
							name: 'Survival of the Sickest',
							authors: ['Sharon Moalem'],
							notes: 'For school'
						}
					]
				},
				{
					date: undefined,
					items: [
						{
							name: 'Data Feminism',
							authors: ['Catherine D’Ignazio', 'Lauren Klein'],
							notes: 'From Literati',
							thoughts:
								'I’ve read several chapters for different university courses, but have yet to read it in full. The chapters I have read give guidance on how to work with data in ways that surface humanity, challenge power and retain context.'
						},
						{
							name: 'The Other Wes Moore',
							authors: ['Wes Moore'],
							notes: 'For school'
						},
						{
							name: 'How Charts Lie: Getting Smarter about Visual Information',
							authors: ['Alberto Cairo']
						},
						{ name: 'Siddhartha', authors: ['Hermann Hesse'], notes: 'For school' },
						{
							name: 'Delusions of Gender: How Our Minds, Society, and Neurosexism Create Difference',
							authors: ['Cordelia Fine']
						},
						{ name: 'Crazy Rich Asians', authors: ['Kevin Kwan'] },
						{ name: 'A Long Way Gone', authors: ['Ishmael Beah'] }
					]
				}
			]
		},
		{
			category: 'Film',
			lists: [
				{
					date: 2026,
					items: [
						{
							name: 'Avengers: Doomsday',
							startDate: new TemporalDate(2026, 12, 27),
							finishDate: new TemporalDate(2026, 12, 27),
							notes: 'At AMC Empire 25 with Arun and Ayan',
							thoughts:
								'Disjointed. Meaninglessness. Waste of a summer. Rowdy kids in the theater. They should have cast Robert Pattinson.'
						},
						{
							name: 'Howl’s Moving Castle',
							startDate: new TemporalDate(2026, 12, 11),
							finishDate: new TemporalDate(2026, 12, 13),
							notes: `On HBO Max; with Josh and Marie`
						},
						{
							name: 'Wildwood',
							startDate: new TemporalDate(2026, 11, 15),
							finishDate: new TemporalDate(2026, 11, 15),
							notes: 'At AMC Tysons Corner 16 with Aadit and Yutao',
							thoughts: `Insane way to open. Very impressive combination of stop 
							motion and animation. Ever so slightly distracting jittering and 
							lighting flickers. The connection between Prue’s parents and 
							the Dowager Governess felt silly.`
						},
						{
							name: 'You Can See Everything',
							startDate: new TemporalDate(2026, 10, 25),
							finishDate: new TemporalDate(2026, 10, 25),
							notes: 'At Regal Gallery Place with Kay',
							highlight: true,
							thoughts: `Elizabeth Holmes to Nathan Fielder: “you can see everything.” 
							That’s what she says after allowing him to stay in her and Billy’s
							rental house. The word “can” plays a critical role in the phrase,
							and in a back-and-forth between Holmes and Fielder about what the
							Edison was capable of. Holmes viewed the Edison as a platform that
							could, in theory, run a multitude of tests, even if not all of the
							tests were yet available. Fielder argues that Theranos was not 
							explicit in characterizing the theoretical aspects of the platform,
							instead implying (with “can”) that Edison was already capable of 
							running the many tests. In theory, Fielder can see everything, 
							but of course he’s not capable of that in praxis. [An aside: there’s 
							been a lot of Barack Obama on my feeds as he’s been campaigning
							for the various Democratic candidates running in the midterm elections. 
							I can’t help but tie in the famous slogan, “Yes, we can!” All of that 
							potential! All of that, in theory! Rest in peace, Dolores Huerta.] 
							Fielder does not try to relitigate the science. In that sense, he 
							already cannot see everything. And even if Fielder was replaced or joined
							by a scientist who could, they still would not be able to see <i>everything</i>.
							Nor can anyone else, really. Maybe God? I always find myself coming back
							to the ideas of God’s eye view, the God trick, the view from nowhere,
							Donna Haraway’s situated knowledges. Journalism, computer science, data, 
							science, health, the documentary format vie to be objective but
							are all situated in biases, perspectives. Acknowledging that is 
							important in any work. Fielder largely ditches the common documentarian 
							attempts at God—wide angles, drone shots, authoritative voices—for 
							close, intimate, grounded shots with a monotone, sometimes funny, 
							guide. As a character in the film, he’s situated, susceptible to 
							manipulation. It makes us (and Amanda Seyfried) question whether that 
							affects how he operated as a filmmaker during filming and post-production.
							He even got in the water with her! Billy Evans is at his most 
							confrontational when there are other characters around who say or 
							suggest negative details about him or Holmes. Evans reveals himself 
							in these encounters: first nudging Holmes’ father to join for family 
							time instead of fielding questions (only for family time to be Evans and 
							Holmes talking business), then demanding Fielder end his interview with a 
							Theranos 2.0 employee, and finally when he lashes out at Seyfried. 
							The tech bro caricature has always been about control, narcissism, 
							sexism, hubris. Now they’re right-wing, gun-toting Californians 
							living in Texas. As with Sunny Balwani, it’s unclear whether Holmes 
							is a true partner to, or being controlled by Evans.`
						},
						{
							name: 'The Social Network',
							startDate: new TemporalDate(2026, 10, 11),
							finishDate: new TemporalDate(2026, 10, 11),
							notes: 'On Tubi',
							thoughts: `Mark, rejected by established social orders (in
							large part by his inability to empathize with others), attempts to
							create his own. Did it even work? Despite the disruptive framing, 
							Mark still seeks acceptance from certain people and established 
							institutions: Sean Parker, Peter Thiel, Erica Albright. Facebook
							would not have taken off if not for The Phoenix, only possible because
							of Eduardo Saverin. In retrospect, the lawsuits depicted in the film
							seem quite silly, trite, frivolous, in comparison to the globally 
							disastrous impacts Facebook has had on the world: the 2017 
							Rohingya genocide, political misinformation and polarization, 
							increased levels of teenage anxiety and depression. Perhaps they
							are valuable in showcasing Mark’s narrow, flippant approach to
							running his platform. Also, I had not fully connected that the Winklevoss
							twins, top contributors to Republican campaigns, were involved in 
							the Facebook story.`
						},
						{
							name: 'Brokeback Mountain',
							startDate: new TemporalDate(2026, 10, 10),
							finishDate: new TemporalDate(2026, 10, 11),
							notes: 'With Josh',
							thoughts: `The aging is brutal. Ennis gets to live, but what kind of life?`
						},
						{
							name: 'A Poet',
							startDate: new TemporalDate(2026, 10, 7),
							finishDate: new TemporalDate(2026, 10, 7),
							notes: 'On Mubi; with Josh and Rees',
							thoughts: `Sharp. Glad it retained the humor even as the plot got 
							more serious. Art need not have overtly political messages.`
						},
						{
							name: 'Spider-Man: Brand New Day',
							startDate: new TemporalDate(2026, 9, 25),
							finishDate: new TemporalDate(2026, 9, 25),
							notes: 'At Regal Gallery Place',
							thoughts: `Not a day goes by.`,
							highlight: true
						},
						{
							name: 'The Fantastic Four: First Steps',
							startDate: new TemporalDate(2026, 9, 24),
							finishDate: new TemporalDate(2026, 9, 24),
							notes: 'On Disney+',
							thoughts: `Nice aesthetics. The Thing’s subplot with Rachel Rozman
							felt forced. Thankful that there were not many action scenes.`
						},
						{
							name: 'Band of Brothers: Legacy',
							startDate: new TemporalDate(2026, 9, 12),
							finishDate: new TemporalDate(2026, 9, 12),
							notes: 'On HBO Max',
							thoughts: `Any thoughtful remark around 9/11 usually makes me tear up.`
						},
						{
							name: 'The Hobbit: The Battle of the Five Armies',
							startDate: new TemporalDate(2026, 9, 10),
							finishDate: new TemporalDate(2026, 9, 12),
							thoughts: `Everyone is so annoying! Some of the physics and fight
							scenes were a little silly.`,
							notes: 'On HBO Max; extended edition; with Josh'
						},
						{
							name: 'The Hobbit: The Desolation of Smaug',
							startDate: new TemporalDate(2026, 9, 6),
							finishDate: new TemporalDate(2026, 9, 7),
							thoughts: `More plot! Legolas is so cool.`,
							notes: `On HBO Max; extended edition; with Josh`
						},
						{
							name: 'Thunderbolts*',
							thoughts: `Many things gone dark: Selina Meyer, Thanos, Captain 
							America. The magazine spreads during the end credits were fun.`,
							finishDate: new TemporalDate(2026, 9, 4),
							notes: 'On Disney+'
						},
						{
							name: 'Captain America: Brave New World',
							startDate: new TemporalDate(2026, 8, 30),
							finishDate: new TemporalDate(2026, 9, 1),
							notes: 'On Disney+',
							thoughts: `Joseph McCarthy would’ve known.`
						},
						{
							name: 'Deadpool & Wolverine',
							startDate: new TemporalDate(2026, 8, 29),
							finishDate: new TemporalDate(2026, 8, 30),
							notes: 'On Disney+',
							thoughts: `Holy cameos. You don’t get to see many uncut action 
							scenes from the MCU. The Deadpool Corps sequence near the end was 
							great. The humor gets a little old but has its moments. Sweet
							video during the end credits.`
						},
						{
							name: 'The New Mutants',
							finishDate: new TemporalDate(2026, 8, 27),
							thoughts: 'It passed the Bechdel test I guess.',
							notes: 'On Disney+'
						},
						{
							name: 'Deadpool 2',
							finishDate: new TemporalDate(2026, 8, 26),
							thoughts: 'Sharper than the first one. Good music.',
							notes: 'On Disney+'
						},
						{
							name: 'Deadpool',
							startDate: new TemporalDate(2026, 8, 18),
							finishDate: new TemporalDate(2026, 8, 25),
							thoughts: 'Subversion did not work.',
							notes: 'On Disney+'
						},
						{
							name: 'The Hobbit: An Unexpected Journey',
							startDate: new TemporalDate(2026, 8, 15),
							finishDate: new TemporalDate(2026, 8, 18),
							thoughts: `Some cool battle scenes. Silly tropes at times.`,
							notes: 'On HBO Max; with Josh'
						},
						{
							name: 'Logan',
							finishDate: new TemporalDate(2026, 8, 17),
							notes: 'On Disney+',
							highlight: true,
							thoughts: `A welcome change of pace for a Marvel movie. I think
							Logan gets his happy end, not one via a self-inflicted adamantium
							gunshot wound.`
						},
						{
							name: 'Hoppers',
							finishDate: new TemporalDate(2026, 8, 7),
							notes: 'On Disney+',
							thoughts: `Robert Moses will pay. Cute movie, even if they did
							cause millions in damages.`
						},
						{
							name: 'Obsession',
							finishDate: new TemporalDate(2026, 8, 7),
							notes: 'On Peacock',
							thoughts: `Dumb people, dumb decisions. Bear is a coward. I did 
							scream when Nikki killed Sarah. Very gruesome movie.`
						},
						{
							name: 'The Wolverine',
							finishDate: new TemporalDate(2026, 8, 5),
							notes: 'On Disney+',
							thoughts: `Heavy on familicide. Yashida very clearly articulates
							reasons against living forever yet still wants to. His family is
							his legacy, no?`
						},
						{
							name: 'The Odyssey',
							finishDate: new TemporalDate(2026, 8, 1),
							notes: 'At AMC Magic Johnson Capitol Center 12 in IMAX',
							thoughts: `Phenomenal music and sound design: the majestic bow
							strum, the wrath of the gods, the cacophony of being inside the 
							horse, of the battles, of the burning of Troy, the frantic animal 
							crew banging on the door. Circe molding the men into pigs was so
							disturbing! The several island chase sequences were chilling each 
							time. I appreciated the more modern vernacular.`,
							highlight: true
						},
						{
							name: 'X-Men Origins: Wolverine',
							finishDate: new TemporalDate(2026, 7, 24),
							notes: 'On Disney+',
							thoughts: `Charles Xavier plays deus ex machina, but not for the 
							plot line that more greatly affects mutant life. That really
							brought me out of the movie but I generally did enjoy getting 
							more of Logan’s story.`
						},
						{
							name: 'Dark Phoenix',
							finishDate: new TemporalDate(2026, 7, 17),
							notes: 'On Disney+',
							thoughts: `Confused about the canon timeline.`
						},
						{
							name: 'X-Men: Apocalypse',
							finishDate: new TemporalDate(2026, 7, 8),
							notes: 'On Disney+',
							thoughts: `More blipping.`
						},
						{
							name: 'X-Men: Days of Future Past',
							finishDate: new TemporalDate(2026, 7, 6),
							notes: 'On Disney+',
							thoughts: `I love the Quicksilver bullet scene.`
						},
						{
							name: 'X-Men: First Class',
							finishDate: new TemporalDate(2026, 7, 6),
							notes: 'On Disney+',
							thoughts: `I enjoyed the historical geopolitical aspect of the 
							movie, and that Magneto is not built as a villain. The accents for
							apparent Germans continue to feel silly to me.`
						},
						{
							name: 'X-Men: The Last Stand',
							finishDate: new TemporalDate(2026, 7, 5),
							notes: 'On Disney+',
							thoughts: `The blip before blips.`
						},
						{
							name: 'X2',
							finishDate: new TemporalDate(2026, 7, 4),
							notes: 'On Disney+',
							thoughts: `Surely Bobby could have frozen the water that broke
							from the dam.`
						},
						{
							name: 'X-Men',
							finishDate: new TemporalDate(2026, 7, 4),
							notes: 'On Disney+',
							thoughts: `Action felt flimsy.`
						},
						{
							name: 'The Marvels',
							finishDate: new TemporalDate(2026, 6, 30),
							notes: 'On Disney+',
							thoughts: `I generally liked the teleportation premise.`
						},
						{
							name: 'Ghost in the Shell',
							year: 1995,
							finishDate: new TemporalDate(2026, 6, 13),
							notes: 'On YouTube',
							thoughts: `Great detail work. Happy to finally see the scene
							behind the keyboard fingers. I feel I did not entirely follow the
							plot, especially what “sections” are and how they relate to each
							other. Despite being a Japanese movie, I think there can still be
							critical racial and gender questions asked about what it means to
							portray an Asian woman prominently as a nude shell of a person, 
							able to be “merged” with some puppet master. The artificial 
							intelligence thoughts were nice, but not particularly novel in the
							modern discourse.`
						},
						{
							name: 'The Amateur',
							finishDate: new TemporalDate(2026, 5, 23),
							notes: 'On Hulu',
							thoughts: `The film unfortunately uses elements typical for 
							“hacking” media: monospaced fonts, an absurd number of monitors,
							futuristic-sounding blips and boops, windows popping up all at once 
							for no reason, and so on. Some of the action sequences did feel
							creative, given Charlie’s hesitancy with murder.`
						},
						{
							name: 'Rosemead',
							finishDate: new TemporalDate(2026, 5, 22),
							notes: 'On Hulu',
							highlight: true,
							thoughts: `Horrifying, scary, disturbing, soul-crushing in the way
							where you hope to yourself that something like that will never 
							manifest in the real world. But it did happen, to a real family, 
							in the real world.`
						},
						{
							name: 'The Devil Wears Prada 2',
							finishDate: new TemporalDate(2026, 5, 7),
							notes: 'At AMC Courthouse Plaza 8',
							thoughts: `I was pleasantly surprised about the journalism themes.
							Incredible timing, really! With the layoffs and awards and all.
							Loved the mention of interactive journalism. The caricatures were
							well done. Is Andy really making that much as a journalist? They 
							tried to make her apartment at the start of the movie be 
							dysfunctional (with the dirty laundry), but it looked rather large
							and pristine. I did not think Andy’s dating subplot was necessary.
							Yes, journalism is in fact more important than contracting on
							buildings. Cameos galore! Shoutout Kara Swisher.`
						},
						{
							name: 'The Drama',
							finishDate: new TemporalDate(2026, 5, 1),
							notes: 'At Landmark Atlantic Plumbing Cinema',
							thoughts: `There was too much vomiting. Impressive, deceptive
							perhaps, for Emma to hide such a significant part of her life from 
							Charlie. I feel it reflects poorly on their relationship that they 
							hadn’t explored each other to that extent. I’d think you’d want to 
							be comfortable enough with your soon-to-be life partner as to be 
							radically transparent with them (even for something so as heinous 
							as attempting a school shooting) in an unforced conversation. And 
							for that conversation to happen mere days before your wedding!
							Maybe the conversation would have happened on its own in a more
							natural setting in due time. But love realistically does not exist
							in a vacuum; it’s filled with interactions with others that might
							make you question your love. I think Rachel did something far 
							worse than Emma. I felt her reaction about Emma’s divulgence was 
							unwarranted. Sam is barely a character and we don’t get a sense of
							how close they are to each other. Emma’s fixation on the DJ
							smoking heroin also seemed extreme to me. I suppose the movie is 
							meant to be hyperbolic, punchy, dramatic even. It just makes 
							things hard to believe. There was a charm to the movie. I enjoyed 
							the scenes where they reenacted meeting each other, their inside 
							jokes. There was too much obnoxious laughter in the theater at 
							moments I thought were not especially funny. I also unforunately 
							missed the first couple of minutes after running late from a happy 
							hour. Alas.`
						},
						{
							name: 'A Man Called Ove',
							finishDate: new TemporalDate(2026, 4, 24),
							notes: 'On Tubi',
							thoughts: `I think I prefer the remake because I feel some things were lost in translation and for my
							better understanding of American culture and setting. I do like that this original version included more
							in building Otto’s past in the flashbacks.`
						},
						{
							name: 'A Man Called Otto',
							finishDate: new TemporalDate(2026, 4, 23),
							notes: 'On Hulu',
							highlight: true,
							thoughts: `Never kill yourself. Despite his disposition, Otto is in fact a luchador. He is a man deeply dedicated in his fight 
							for justice and building community. Corporations (Dye & Merica, the steel plant and the bus company), through greed, 
							negligence and crime tried to ruin his life. Despite it all, Otto’s still got a big heart. I appreciated the themes around
							accessibility and gender.`
						},
						{
							name: '(500) Days of Summer',
							finishDate: new TemporalDate(2026, 4, 23),
							notes: 'On Hulu',
							thoughts: `I enjoyed the non-linear structure. The IKEA scene was fun. I also have an irrational fear/nightmare/thought of my teeth falling out.
							Should we stop relying on strangers putting words into our mouths to express how we feel? Maybe that’d be easy for greeting cards, but what about for 
							music, movies, art, media and culture more broadly? And what does it mean for someone to be a part of that ecosystem? “There’s enough bullshit in the world
							without my help.” The lady at the end being named Autumn made me laugh.`,
							highlight: true
						},
						{
							name: 'After Yang',
							finishDate: new TemporalDate(2026, 4, 22),
							notes: 'On Kanopy',
							thoughts: `The thought that the search for tea is more interesting than the taste; is that an orientalist mindset? 
							To explore, find, understand, catalogue, extract but ultimately not immerse and embrace the experience.
							Why long to search for tea if you don’t stop to enjoy it? Jake does ultimately concede that the taste too is interesting,
							but only after Yang questions him about it. It is also notable that Jake’s introduction to tea is through a
							Western documentary set in China. Does Jake know tea? Maybe, through his rituals and ability to speak on it. Tragically,
							this makes Yang feel that he does not know tea either. What makes someone Asian? Is knowing “Chinese fun facts” enough?
							I loved the dance scene at the beginning.`,
							highlight: true
						},
						{
							name: 'Pacific Rim Uprising',
							finishDate: new TemporalDate(2026, 4, 22),
							notes: 'On Hulu',
							thoughts: `I found it hard to care about the characters. The dialogue felt lacking and the attempts at humor were too frequent and often misplaced. Jaegar and Kaiju fight scenes were nice, I guess.`
						},
						{
							name: 'Passengers',
							finishDate: new TemporalDate(2026, 4, 22),
							notes: 'On Hulu',
							thoughts: `The male loneliness epidemic, now in space. Jim could’ve taken this chance to make a male friend (Arthur aside).
							On a more serious note, a woman’s life shouldn’t be destroyed at the whim of a man who can’t find happiness on his own. 
							Regardless, I did like the overarching thought that you can’t wait for the perfect conditions to live out a life.`
						},
						{
							name: 'Soul Plane',
							finishDate: new TemporalDate(2026, 4, 21),
							notes: 'On YouTube',
							thoughts: 'There’s so much space in that plane!'
						},
						{
							name: 'The Hunger Games: The Ballad of Songbirds & Snakes',
							finishDate: new TemporalDate(2026, 4, 21),
							notes: 'On Hulu',
							thoughts: 'Rachel Zegler has a beautiful voice.'
						},
						{
							name: 'Coach Carter',
							finishDate: new TemporalDate(2026, 4, 20),
							notes: 'On YouTube',
							thoughts: `I did not understand why Timo Cruz left the team the second time. 
							I thought his mindset had changed with his time under Carter’s coaching. Cruz’s (and Renny’s) subplot felt pretty thin.
							More generally, the characters’ viewpoints on the contract and lockout felt bizarre.`
						},
						{
							name: 'The Intern',
							finishDate: new TemporalDate(2026, 4, 20),
							notes: 'On YouTube',
							thoughts: 'Some funny bits. Good chemistry between Anne Hathaway and Robert De Niro.'
						},
						{
							name: 'The Devil Wears Prada',
							finishDate: new TemporalDate(2026, 4, 12),
							notes: 'On Hulu',
							thoughts:
								'What an iconic New York City opening montage! I am obsessed with the song too.'
						},
						{
							name: 'Project Hail Mary',
							finishDate: new TemporalDate(2026, 4, 12),
							notes: 'At AMC Georgetown 14 in IMAX',
							thoughts: `The movie was stunning visually and audibly; I particularly enjoyed the scenes in Adrian’s Petrova line and lower atmosphere.
							I also enjoyed the ship and EVA suit aesthetics. I am a sucker for the NASA worm logo. Sorry, meatball. There are expectedly changes and 
							details cut from the novel but I think the differences were fine and didn’t diverge from the larger plot points. A fine package. I think 
							Andy Weir tried to establish a humorous tone in the novel (at least between Dr. Grace and Rocky), but the movie did a better job at delivering 
							that. This felt like a nice cap to the past two weeks of reading the novel and consuming the Artemis II mission. 
							Amaze, amaze, amaze.`,
							highlight: true
						},
						{
							name: 'Paprika',
							finishDate: new TemporalDate(2026, 4, 5),
							notes: 'At the National Museum of Asian Art with Josh',
							highlight: true,
							thoughts: `Confusing and wild, in a beautiful dream-like way. 
							How can the dream of one influence, perhaps corrupt, the dreams of the many? 
							How can a central figure delude a collective to march, salute, hail to oblivion?
							I can imagine how vulnerable it must feel to have someone invade your consciousness. A bad trip. 
							As someone who produces on the Internet, I appreciated the immersive totality of the 2000s-era radioclub.jp website.
							The themes I most picked up on: autonomy, childhood, the human body. The chairman, disabled and bound to a wheelchair, 
							wishes to use Osanai’s body for his own dreams. And Osanai himself violates the autonomy of Dr. Chiba/Paprika’s body. 
							Konakawa is finally able to free himself and realize his abandoned film dream.`
						},
						{
							name: 'Dune',
							finishDate: new TemporalDate(2026, 3, 24),
							thoughts: `Cool worldbuilding and sound. I’d have to think more about whether the movie’s Middle Eastern metaphors are appropriate. A name like Lisan al-Gaib feels a tad uninspired.`
						},
						{
							name: 'Ghostbusters',
							year: 1984,
							finishDate: new TemporalDate(2026, 3, 21),
							notes: 'On Hulu',
							thoughts: 'Acting, pacing and dialogue felt disjointed.'
						},
						{
							name: 'The Revenant',
							finishDate: new TemporalDate(2026, 3, 21),
							notes: 'On Hulu',
							thoughts: 'Horrifying horse violence.'
						},
						{
							name: 'In the Mood for Love 2001',
							finishDate: new TemporalDate(2026, 2, 14),
							notes: 'At Angelika Film Center on Houston',
							thoughts: `The short film releases the tension around physical intimacy, 
							though of course the characters in this film are not Mrs. Chan and Mr. Chow. 
							Maybe in a past life.`
						},
						{
							name: 'In the Mood for Love',
							finishDate: new TemporalDate(2026, 2, 14),
							notes: 'At Angelika Film Center on Houston',
							highlight: true,
							thoughts: `The colors, the music, the dresses — all stunning. At times confusing, either things being lost in
							translation or lack of spatial context. The lines also blurred when Mrs. Chan and Mr. Chow acted out how their spouses
							talked to each other, or how they would talk to their spouses — when are they their spouses and when are they themselves?
							I suppose the blurriness is the point. The visual absence of the spouses was powerful in creating distance.
							Absent any physical intimacy beyond holding hands, the tension between Mrs. Chan and Mr. Chow is never resolved, at least not on screen.`
						}
					]
				},
				{
					date: 2025,
					items: [
						{
							name: 'Before Midnight',
							finishDate: new TemporalDate(2025, 12, 30),
							notes: 'On YouTube',
							thoughts: `I enjoyed the trilogy as a whole. The physical changes in the actors over decades made the progression
							in themselves and their relationship feel believable. Love is perhaps at its most innocent when composed of just two
							people existing in some ephemeral place or existence together. Life — through family, friends and work — complicates
							love as in the second and third movies. To love, in a real world, is to endure with all of life’s necessary complexities.`
						},
						{
							name: 'Before Sunset',
							finishDate: new TemporalDate(2025, 12, 30),
							notes: 'On YouTube'
						},
						{
							name: 'Before Sunrise',
							finishDate: new TemporalDate(2025, 12, 30),
							notes: 'On YouTube',
							highlight: true
						},
						{
							name: 'Moonlight',
							finishDate: new TemporalDate(2025, 12, 29),
							notes: 'On YouTube',
							thoughts: `I thought the scene of Juan teaching Chiron to swim was beautiful — the colors, the camera positioning, the act itself.`,
							highlight: true
						},
						{
							name: 'Wicked: For Good',
							finishDate: new TemporalDate(2025, 11, 21),
							notes: 'At AMC Courthouse Plaza 8 with Agnes and Josh',
							thoughts: `I think it was fine. The musical numbers were less memorable than the ones from the first part.`
						},
						{
							name: 'Wicked',
							finishDate: new TemporalDate(2025, 10, 30),
							notes: 'On YouTube',
							thoughts: 'I dresssed as Elphaba (yes, with green face paint) on Halloween.'
						},
						{
							name: 'Kiki’s Delivery Service',
							finishDate: new TemporalDate(2025, 8, 30),
							notes: 'With April, Frank and Sharon'
						},
						{
							name: 'Independence Day',
							finishDate: new TemporalDate(2025, 7, 20),
							notes: 'On YouTube'
						},
						{
							name: 'The Day After Tomorrow',
							finishDate: new TemporalDate(2025, 7, 19),
							notes: 'On YouTube',
							thoughts: `Love a snowy New York City backdrop in any movie.`
						},
						{
							name: 'When Harry Met Sally',
							highlight: true,
							finishDate: new TemporalDate(2025, 7, 14),
							notes: 'On Pluto TV; with Sophia'
						},
						{
							name: 'Tron: Legacy',
							finishDate: new TemporalPartialDate(2025, 7),
							thoughts: `Tron: Legacy improved on the original by creating a world with more definition beyond the lines and shapes in the cyberspace from the original movie.`
						},
						{
							name: 'Tron',
							finishDate: new TemporalPartialDate(2025, 7),
							thoughts: `I can understand that the cyberspace concept was in vogue, but I can’t get 
							behind the idea of physical entities acting “inside” some abstract computer software world.
							The visuals also felt lacking, though I know that CGI was novel in the 1980s.`
						},
						{
							name: 'The Untouchables',
							finishDate: new TemporalDate(2025, 6, 28),
							notes: 'On Paramount+',
							thoughts: `I finally understand what Dr. Dre meant in California Love.`
						},
						{
							name: 'The Rules of Attraction',
							finishDate: new TemporalDate(2025, 6, 26),
							notes: 'On Tubi'
						},
						{
							name: 'American Psycho',
							highlight: true,
							finishDate: new TemporalDate(2025, 6, 26),
							notes: 'On Paramount+',
							thoughts: `Psychotic indeed. Is this what happens to those soulless, good-looking New York City suits?`
						},
						{
							name: 'War of the Worlds',
							finishDate: new TemporalDate(2025, 6, 25),
							notes: 'On Paramount+'
						},
						{
							name: 'The Boy in the Striped Pyjamas',
							highlight: true,
							finishDate: new TemporalDate(2025, 6, 23),
							notes: 'On Paramount+'
						},
						{
							name: 'Braveheart',
							finishDate: new TemporalDate(2025, 6, 22),
							notes: 'On Paramount+'
						},
						{
							name: 'Pulp Fiction',
							finishDate: new TemporalDate(2025, 6, 22),
							notes: 'On Paramount+'
						},
						{
							name: 'The Italian Job',
							year: 2003,
							finishDate: new TemporalDate(2025, 6, 22),
							notes: 'On Paramount+'
						},
						{
							name: 'Tropic Thunder',
							finishDate: new TemporalDate(2025, 6, 22),
							notes: 'On Paramount+'
						},
						{ name: 'Flight', finishDate: new TemporalPartialDate(2025, 6) },
						{
							name: 'Reservoir Dogs',
							highlight: true,
							finishDate: new TemporalPartialDate(2025, 6)
						},
						{ name: 'Edge of Tomorrow', finishDate: new TemporalPartialDate(2025, 6) },
						{
							name: 'The Last Samurai',
							notes: 'On Paramount+',
							finishDate: new TemporalDate(2025, 6, 3)
						},
						{
							name: 'Jack Reacher',
							notes: 'On Paramount+',
							finishDate: new TemporalDate(2025, 6, 2)
						},
						{
							name: 'Top Gun: Maverick',
							notes: 'On Paramount+',
							finishDate: new TemporalDate(2025, 6, 2)
						},
						{ name: 'Top Gun', notes: 'On Paramount+', finishDate: new TemporalDate(2025, 6, 2) },
						{
							name: 'Transformers: Rise of the Beasts',
							notes: 'On Paramount+',
							finishDate: new TemporalDate(2025, 6, 1)
						},
						{ name: 'Bumblebee', notes: 'On Paramount+', finishDate: new TemporalDate(2025, 6, 1) },
						{
							name: 'Transformers: The Last Knight',
							notes: 'On Paramount+',
							finishDate: new TemporalDate(2025, 5, 27)
						},
						{
							name: 'Transformers: Age of Extinction',
							notes: 'On Paramount+',
							finishDate: new TemporalDate(2025, 5, 23)
						},
						{
							name: 'Mission: Impossible — Dead Reckoning',
							notes: 'On Paramount+',
							finishDate: new TemporalPartialDate(2025, 5)
						},
						{
							name: 'Mission: Impossible — Fallout',
							notes: 'On Paramount+',
							finishDate: new TemporalPartialDate(2025, 5)
						},
						{
							name: 'Mission: Impossible — Rogue Nation',
							notes: 'On Paramount+',
							finishDate: new TemporalPartialDate(2025, 5)
						},
						{
							name: 'Mission: Impossible — Ghost Protocol',
							notes: 'On Paramount+',
							finishDate: new TemporalPartialDate(2025, 5)
						},
						{ name: 'Mission: Impossible III', finishDate: new TemporalPartialDate(2025, 5) },
						{ name: 'Mission: Impossible II', finishDate: new TemporalPartialDate(2025, 5) },
						{ name: 'Mission: Impossible', finishDate: new TemporalPartialDate(2025, 5) },
						{
							name: 'No Hard Feelings',
							finishDate: new TemporalPartialDate(2025, 5),
							thoughts: `This was mostly an uncomfortable situation to watch. I liked the Maneater rendition.`
						},
						{
							name: 'The Secret Life of Walter Mitty',
							year: 2013,
							finishDate: new TemporalDate(2025, 5, 21),
							thoughts: `The movie explores the wandering mind of Walter Mitty, a mundane office employee at Life magazine. It is relatively straightforward in the approach,
							developing from fantastical daydreams to actualizing an adventure to find a photo negative. After watching Severance,
							I appreciate this film as a foundation or first pass for Ben Stiller in developing a more ambitious project on our relationship to work.
							The use of Space Oddity in the film served as an entry point for me to explore David Bowie music.`
						},
						{
							name: 'Cloudy with a Chance of Meatballs 2',
							finishDate: new TemporalDate(2025, 5, 21)
						},
						{
							name: 'Cloudy with a Chance of Meatballs',
							finishDate: new TemporalDate(2025, 5, 21)
						},
						{
							name: 'Conclave',
							highlight: true,
							finishDate: new TemporalDate(2025, 5, 5),
							thoughts: `The drama, the colors and the costumes all felt at place. A helpful and entertaining watch for me in the days prior to the actual papal conclave.`
						},
						{
							name: 'Sinners',
							thoughts: `As a whole, I did not immediately love Sinners after seeing it. 
								Michael B. Jordan’s dual role, the musical elements and historical worldbuilding were impressive. 
								I also enjoyed learning about the Asian American presence in the early 20th century South.
								The vampire plot caught me off guard, and parts of the second half felt rushed.
								I can still appreciate the larger themes of the movie, some of which I admittedly did not fully understand
								until consuming media about the film such as F.D Signifier’s video on the movie and Black art.
								`,
							highlight: true,
							finishDate: new TemporalDate(2025, 5, 4),
							notes: 'With Sophia'
						},
						{
							name: 'Arrival',
							finishDate: new TemporalDate(2025, 4, 8),
							thoughts: `The concepts around time and human-alien communication felt novel.`
						},
						{ name: 'Frances Ha', finishDate: new TemporalDate(2025, 4, 7) },
						{ name: 'The Good Shepherd', finishDate: new TemporalDate(2025, 4, 6) },
						{ name: 'Patriots Day', finishDate: new TemporalDate(2025, 4, 6) },
						{ name: 'Marvelous and the Black Hole', finishDate: new TemporalDate(2025, 4, 6) },
						{
							name: 'Always Be My Maybe',
							finishDate: new TemporalPartialDate(2025, 4),
							thoughts: `The Keanu Reeves bit was so unexpected but very funny.`
						},
						{
							name: 'The Half of It',
							finishDate: new TemporalDate(2025, 4, 5),
							thoughts: `I thought the starting premise was crazy but ultimately a welcome deviation on traditional roles of Asian kids.`
						},
						{
							name: 'Marriage Story',
							highlight: true,
							finishDate: new TemporalDate(2025, 4, 5)
						},
						{ name: 'Unbroken', finishDate: new TemporalDate(2025, 4, 5) },
						{
							name: 'Take Out',
							highlight: true,
							authors: ['Sean Baker', 'Shih-Ching Tsou'],
							thoughts: `A raw film from Baker and Tsou about Ming, an undocumented Chinese immigrant working 
							as a deliveryman in New York City during the early 2000s. I don’t know much about my father.
							Certainly Ming’s story is not my father’s. But I felt a certain lineage and bond to it all 
							as the child of Chinese immigrants who built a life through struggle at a Chinese restaurant in New York City.
							The early childhood sensations all flooded back to me — the cigarette smoke, the neon light, 
							the claustrophobic restaurant kitchen, the delivery bike, the torrential downpour.`,
							finishDate: new TemporalDate(2025, 3, 30)
						},
						{
							name: 'Closing Dynasty',
							finishDate: new TemporalDate(2025, 3, 30),
							notes: 'On Netflix'
						},
						{
							name: 'To All the Boys: Always and Forever',
							finishDate: new TemporalDate(2025, 3, 30),
							notes: 'On Netflix'
						},
						{
							name: 'To All the Boys: P.S. I Still Love You',
							finishDate: new TemporalDate(2025, 3, 30),
							notes: 'On Netflix'
						},
						{ name: 'The Fault in Our Stars', finishDate: new TemporalDate(2025, 3, 29) },
						{
							name: 'Before We Go',
							finishDate: new TemporalDate(2025, 3, 26),
							notes: 'On YouTube'
						},
						{
							name: 'World War Z',
							finishDate: new TemporalDate(2025, 3, 26),
							notes: 'On YouTube'
						},
						{
							name: 'White House Down',
							finishDate: new TemporalDate(2025, 3, 26),
							notes: 'On YouTube'
						},
						{
							name: 'Sorry to Bother You',
							highlight: true,
							finishDate: new TemporalPartialDate(2025, 3),
							thoughts: `To compromise on your values for (capitalist) gain is to sacrifice your identity. Sorry to Bother You delivers in a more extravagant and inflated way.`
						},
						{ name: 'Uncharted', finishDate: new TemporalDate(2025, 3, 25) },
						{
							name: '127 Hours',
							highlight: true,
							finishDate: new TemporalDate(2025, 3, 24),
							thoughts: `The exhaustion, utter frustration and scream-inducing horror of being helplessly stuck.`
						},
						{ name: 'Anora', highlight: true, finishDate: new TemporalDate(2025, 3, 23) },
						{ name: 'Transformers: Dark of the Moon', finishDate: new TemporalDate(2025, 3, 23) },
						{
							name: 'Transformers: Revenge of the Fallen',
							finishDate: new TemporalDate(2025, 3, 23)
						},
						{ name: 'Transformers', finishDate: new TemporalDate(2025, 3, 23) },
						{ name: 'Pacific Rim', finishDate: new TemporalDate(2025, 3, 19) },
						{ name: 'Battleship', finishDate: new TemporalPartialDate(2025, 3) },
						{ name: 'The Help', finishDate: new TemporalDate(2025, 3, 17) },
						{ name: 'The Cider House Rules', finishDate: new TemporalPartialDate(2025, 3) },
						{ name: 'Life of Pi', finishDate: new TemporalDate(2025, 3, 16) },
						{ name: 'Almost Famous', finishDate: new TemporalDate(2025, 3, 16) },
						{
							name: 'Eternal Sunshine of the Spotless Mind',
							highlight: true,
							finishDate: new TemporalDate(2025, 3, 16),
							thoughts: 'What an awful thing: to forget a past life. A lovely soundtrack.'
						},
						{ name: '42', highlight: true, finishDate: new TemporalDate(2025, 3, 16) },
						{ name: 'The Breakfast Club', finishDate: new TemporalDate(2025, 3, 15) },
						{
							name: 'Perfect Days',
							finishDate: new TemporalDate(2025, 1, 19),
							notes: 'On YouTube; recommended by Sophia',
							highlight: true,
							thoughts: `Sparse, pleasant. Splendid music. Is ambition the thief of joy?
								For Hirayama, stability and routine seem to be the key to a perfect day.`
						}
					]
				},
				{
					date: 2024,
					items: [
						{
							name: 'Interstellar',
							highlight: true,
							thoughts: `The right way to do time travel. And the saddest consequences.`
						},
						{ name: 'Midway' },
						{ name: 'The Hunger Games: Mockingjay — Part 2' },
						{ name: 'The Hunger Games: Mockingjay — Part 1' },
						{ name: 'The Hunger Games: Catching Fire' },
						{ name: 'The Hunger Games', highlight: true },
						{ name: '2012' },
						{ name: 'Legally Blonde' },
						{ name: 'Clueless' },
						{ name: 'Love in Taipei' },
						{ name: 'Bottoms', highlight: true, thoughts: 'Hilarious and absurd.' },
						{
							name: 'The Lego Movie',
							highlight: true,
							thoughts: `I grew up playing with Lego but it (and other forms of play) largely disappeared from my life as I focused more on schooling. 
							Maybe watching this made me want to play again. Or maybe I was already trying to play more when I watched the movie. 
							Regardless, I’m glad I watched.`
						},
						{
							name: 'Power Rangers',
							year: 2017,
							thoughts: `As someone who dressed as the Red Ranger one cold New York City Halloween, this did not revive my childhood love for the series.`
						},
						{ name: 'The Edge of Seventeen' },
						{ name: 'The Girl Next Door' },
						{ name: 'The Perks of Being a Wallflower', highlight: true },
						{ name: 'A Family Affair', notes: 'On Netflix; with Alessia, Kim, Nicole and Sarah' },
						{
							name: 'Inside Out 2',
							finishDate: new TemporalDate(2024, 6, 18),
							notes:
								'At Landmark’s E Street Cinema with summer 2024 Washington Post newsroom interns'
						},
						{
							name: 'Dìdi',
							highlight: true,
							thoughts: `The story in Dìdi is not my story, but I did resonate with the dynamics of an angry, younger brother to older sister and mother.`
						},
						{
							name: 'Return to Seoul',
							finishDate: new TemporalDate(2024, 1, 20),
							notes: 'At Michigan Theater'
						},
						{
							name: 'The Boy and the Heron',
							highlight: true,
							finishDate: new TemporalDate(2024, 1, 14),
							notes: 'At State Theater with Marie, Oliver, Sophia and Sophia'
						},
						{
							name: 'Past Lives',
							highlight: true,
							finishDate: new TemporalDate(2024, 1, 13),
							notes: 'At Michigan Theater with Marie, Oliver, Sophia and Sophia',
							thoughts: `Bittersweet, as past lives are?`
						}
					]
				},
				{
					date: 2023,
					items: [
						{
							name: 'Midsommar',
							highlight: true,
							thoughts: 'Chilling. Great aesthetics.',
							notes: 'With Sophia'
						},
						{
							name: 'Oppenheimer',
							highlight: true,
							finishDate: new TemporalDate(2023, 7, 30),
							notes: 'At State Theater with Sophia',
							thoughts: `A power outage meant I did not see Barbie and Oppenheimer on the same day. 
							I appreciate that the film extends beyond Hiroshima and Nagasaki and addresses the brewing American 
							fear of communism and the Soviet Union before, during and immediately after the Second World War.
							I also enjoyed seeing Robert Downey Jr. in a post-Marvel role.`
						},
						{
							name: 'Barbie',
							highlight: true,
							finishDate: new TemporalDate(2023, 7, 23),
							notes: 'At State Theater with Sophia',
							thoughts: `Pink pants. Fun time.`
						},
						{
							name: 'Spider-Man: Across the Spider-Verse',
							highlight: true,
							finishDate: new TemporalDate(2023, 6, 13),
							notes: 'At State Theater with Sophia',
							thoughts: `I loved the style of Across the Spider-Verse (and Into the Spider-Verse).
								I felt that animation allowed for very creative uses of cartoon physics, vibrant colors and visual effects.`
						},
						{ name: 'Everything Everywhere All at Once', highlight: true },
						{ name: 'The Grand Budapest Hotel', highlight: true, notes: 'With Sophia' },
						{ name: 'Knives Out', notes: 'With Sophia' },
						{ name: 'Guardians of the Galaxy Vol. 3' },
						{ name: 'Ant-Man and the Wasp: Quantumania' }
					]
				},
				{
					date: 2022,
					items: [
						{
							name: 'Drive My Car',
							startDate: new TemporalDate(2022, 2, 26),
							finishDate: new TemporalDate(2022, 2, 26),
							notes: 'At State Theater with Dora and Alex'
						},
						{ name: 'Ender’s Game' }
					]
				},
				{
					date: 2020,
					items: [
						{
							name: 'Loving Vincent',
							highlight: true,
							thoughts: 'Really a gorgeous movie.',
							finishDate: new TemporalDate(2020, 4, 3)
						}
					]
				},
				{
					date: 2018,
					items: [
						{
							name: 'Spirited Away',
							highlight: true,
							finishDate: new TemporalPartialDate(2018, 7)
						},
						{ name: 'The Godfather Part III', finishDate: new TemporalPartialDate(2018, 7) },
						{
							name: 'The Godfather Part II',
							highlight: true,
							finishDate: new TemporalPartialDate(2018, 7)
						},
						{
							name: 'The Godfather',
							highlight: true,
							finishDate: new TemporalPartialDate(2018, 7)
						},
						{
							name: 'Mean Girls',
							highlight: true,
							startDate: new TemporalDate(2018, 7, 29),
							finishDate: new TemporalDate(2018, 7, 29),
							thoughts: `I was told I was a mix of Regina and Janis in high school.`
						},
						{
							name: 'The Truman Show',
							highlight: true,
							thoughts: `The occasional paranoid thought crosses my mind that there are powerful forces conspiring against me or that I am in a simulation. And then I think back to this movie.`
						},
						{ name: 'Lawrence of Arabia' }
					]
				},
				{
					date: undefined,
					items: [
						{ name: 'The Martian' },
						{ name: 'Catch Me If You Can' },
						{ name: 'In The Heights' },
						{
							name: 'Whiplash',
							highlight: true,
							thoughts: `Jazz but also competition and abuse. There’s a good Adam Neely video about this that put the jazz parts into better perspective for me, as someone who only played jazz in middle school.`
						},
						{ name: 'World Trade Center' },
						{ name: 'Glory' },
						{ name: 'Bao' },
						{ name: '1917' },
						{ name: 'To All the Boys I’ve Loved Before' },
						{ name: 'Hidden Figures', thoughts: `Badass women! Also, what a cast.` },
						{ name: 'Inside Out' },
						{ name: 'Turning Red' },
						{ name: 'Soul' },
						{ name: 'Up' },
						{ name: 'WALL-E' },
						{ name: 'Ratatouille' },
						{ name: 'Cars' },
						{ name: 'The Incredibles' },
						{ name: 'Finding Nemo' },
						{ name: 'Monsters, Inc.' },
						{ name: 'Toy Story 2' },
						{ name: 'A Bug’s Life' },
						{ name: 'Toy Story' },
						{ name: 'Spider-Man: Into the Spider-Verse', highlight: true },
						{ name: 'The Amazing Spider-Man 2' },
						{ name: 'The Amazing Spider-Man' },
						{ name: 'Spider-Man 3' },
						{ name: 'Spider-Man 2' },
						{ name: 'Spider-Man' },
						{ name: 'Black Panther: Wakanda Forever' },
						{ name: 'Thor: Love and Thunder' },
						{ name: 'Doctor Strange in the Multiverse of Madness' },
						{ name: 'Spider-Man: No Way Home' },
						{
							name: 'Eternals',
							thoughts: `Where and how does this connect to the rest of the world?`
						},
						{ name: 'Shang-Chi and the Legend of the Ten Rings' },
						{ name: 'Black Widow' },
						{ name: 'Spider-Man: Far From Home' },
						{ name: 'Avengers: Endgame' },
						{ name: 'Captain Marvel' },
						{ name: 'Ant-Man and the Wasp' },
						{ name: 'Avengers: Infinity War' },
						{ name: 'Black Panther' },
						{ name: 'Thor: Ragnarok', thoughts: `I think Ragnarok had the right amount of humor.` },
						{ name: 'Spider-Man: Homecoming' },
						{ name: 'Guardians of the Galaxy Vol. 2' },
						{ name: 'Doctor Strange' },
						{ name: 'Captain America: Civil War' },
						{ name: 'Ant-Man' },
						{ name: 'Avengers: Age of Ultron' },
						{ name: 'Guardians of the Galaxy', thoughts: `Love the music.` },
						{ name: 'Captain America: The Winter Soldier' },
						{ name: 'Thor: The Dark World' },
						{ name: 'Iron Man 3' },
						{ name: 'The Avengers' },
						{ name: 'Captain America: The First Avenger', thoughts: `Just some Brooklyn boys.` },
						{ name: 'Thor' },
						{ name: 'Iron Man 2' },
						{ name: 'The Incredible Hulk' },
						{ name: 'Iron Man' },
						{ name: 'Jaws' },
						{ name: 'Breakfast at Tiffany’s' },
						{ name: 'All Quiet on the Western Front', year: 2022 },
						{ name: 'The Florida Project', highlight: true },
						{
							name: 'Dunkirk',
							thoughts: `I feel a lot of war movies don’t portray the very real ways civilians contributed. 
							I think the film did a great job showing the scale of the evacuation.`
						},
						{ name: 'Lady Bird' },
						{ name: 'Eighth Grade', highlight: true },
						{ name: 'Ferris Bueller’s Day Off' },
						{ name: 'Crazy Rich Asians', highlight: true },
						{ name: 'Taxi Driver', highlight: true },
						{ name: 'Goodfellas', highlight: true },
						{ name: 'Straight Outta Compton' },
						{ name: 'The Lost City of Z' },
						{ name: 'One Flew Over the Cuckoo’s Nest' },
						{ name: 'Rocky IV' },
						{ name: 'Rocky III' },
						{ name: 'Rocky II' },
						{ name: 'Rocky' },
						{ name: 'Rambo III' },
						{ name: 'Rambo: First Blood Part II' },
						{ name: 'First Blood', highlight: true },
						{ name: 'Downfall', highlight: true, thoughts: `The crash out scene is so well done.` },
						{ name: 'Fury' },
						{
							name: 'Saving Private Ryan',
							thoughts: `Memorable beginning beach scene and end with the tank, plane and pistol.`
						},
						{ name: 'Inglorious Basterds' },
						{ name: 'Full Metal Jacket' },
						{ name: 'Letters from Iwo Jima' },
						{ name: 'Flags of Our Fathers' },
						{ name: 'The Thin Red Line', year: 1998 },
						{ name: 'Hacksaw Ridge' },
						{ name: 'Tora! Tora! Tora!', thoughts: `The better Pearl Harbor movie.` },
						{ name: 'Pearl Harbor' },
						{ name: 'Enemy at the Gates' },
						{ name: 'Patton' },
						{ name: 'Zulu' },
						{ name: 'The Karate Kid', year: 2010 },
						{ name: 'Shawshank Redemption' },
						{ name: 'Good Will Hunting', highlight: true },
						{ name: 'Forrest Gump', highlight: true },
						{ name: 'The Outsiders' },
						{ name: 'Grease' },
						{ name: 'Cast Away' },
						{ name: 'A Beautiful Mind' },
						{ name: 'School of Rock' },
						{ name: 'Lincoln' },
						{
							name: 'The Thinking Game',
							authors: ['DeepMind'],
							highlight: true,
							notes: 'On YouTube',
							url: 'https://www.youtube.com/watch?v=d95J8yzvjbQ'
						},
						{
							name: 'AlphaGo',
							authors: ['DeepMind'],
							highlight: true,
							notes: 'On YouTube',
							url: 'https://www.youtube.com/watch?v=WXuK6gekU1Y'
						},
						{
							name: 'The Fallen of World War II',
							authors: ['Neil Halloran'],
							highlight: true,
							notes: 'On YouTube',
							url: 'https://www.youtube.com/watch?v=DwKPFT-RioU',
							thoughts:
								'An early piece of media that likely influenced my becoming a visual journalist, though of course I did not know it at the time.'
						}
					]
				}
			]
		},
		{
			category: 'Shows',
			lists: [
				{
					date: 'Current',
					items: [
						{
							name: 'Succession',
							notes: 'On HBO Max; with Kay',
							startDate: new TemporalDate(2026, 11, 18)
						},
						{
							name: 'Industry',
							notes: 'On HBO Max; with Josh',
							startDate: new TemporalDate(2026, 7, 2)
						},
						{
							name: 'Abbott Elementary',
							notes: 'On Hulu',
							startDate: new TemporalDate(2025, 6, 28)
						}
					]
				},
				{
					date: 2026,
					items: [
						{
							name: 'The Dropout',
							notes: 'On Hulu',
							startDate: new TemporalDate(2026, 10, 23),
							finishDate: new TemporalDate(2026, 10, 25),
							thoughts: `I watched this the day before seeing You Can See Everything, mostly
							to get caught up to speed with the story of Elizabeth Holmes. I had
							also become aware that Amanda Seyfried would play some role in the
							documentary so I figured it would be worthwhile to see her
							portrayal of Holmes in the show. I feel the show was helpful in
							getting the broad strokes of the story. I pretty quickly understood
							that many of the character details were dramatized even with the
							portrayals of Holmes dancing to Lil Wayne or on a Steve Jobs poster. 
							I thought it was hilarious that one of the first things that 
							happened in the show was the reveal that Holmes’ father worked at Enron.
							Some of the editing was strange to me: when Seyfried’s Holmes was
							cut into clips with Joe Biden, Bill Clinton and Charlie Rose, she 
							looked a bit too high definition for it to be believable. God
							bless journalism!`
						},
						{
							name: 'Lanterns',
							notes: 'On HBO Max; with Josh',
							startDate: new TemporalDate(2026, 9, 13),
							finishDate: new TemporalDate(2026, 10, 4),
							thoughts: `Not every superhero franchise needs to take place
							in New York City (or any city, for that matter). I’m glad that the
							story mostly stays grounded on Earth, despite the looming
							extraterrestrial threats. It’s hard to get behind any of the
							characters for being so stuck in their convictions.`
						},
						{
							name: 'Heated Rivalry',
							thoughts: `Very slow. Shane’s dialogue was especially boring.`,
							notes: 'On HBO Max; with Josh',
							startDate: new TemporalPartialDate(2025, 12),
							finishDate: new TemporalDate(2026, 10, 2)
						},
						{
							name: 'Ted Lasso',
							notes: 'On Apple TV; up to season 3',
							startDate: new TemporalDate(2026, 2, 18),
							finishDate: new TemporalDate(2026, 2, 22),
							thoughts: `Great jokes, inspiring speeches.`
						},
						{
							name: 'Severance',
							notes: 'On Apple TV',
							highlight: true,
							startDate: new TemporalDate(2026, 1, 18),
							finishDate: new TemporalDate(2026, 1, 23),
							thoughts: `The obvious question I asked myself is whether I would ever sever.
							Is it justifiable to work an objectionable job if you live a good life otherwise?
							Maybe I have to some extent already bifurcated my work and personal life.
							
							There was something sinister to me about Gemma Scout being Asian and morphing into
							all of these different innies with different outfits, that the Asian woman’s body is
							the one to be particularly experimented on, identified through ornamentation and changed.`
						},
						{
							name: 'Jet Lag: The Game',
							highlight: true,
							notes: 'On YouTube and Nebula',
							startDate: new TemporalPartialDate(2023, 12)
						}
					]
				},
				{
					date: 2025,
					items: [
						{ name: 'Atlanta', highlight: true, notes: 'On Hulu' },
						{ name: 'You', notes: 'On Netflix' },
						{
							name: 'Veep',
							highlight: true,
							startDate: new TemporalDate(2025, 2, 7),
							finishDate: new TemporalDate(2025, 2, 13),
							notes: 'On HBO Max; recommended by Irena'
						}
					]
				},
				{
					date: 2024,
					items: [
						{ name: 'Masters of the Air', notes: 'On Apple TV' },
						{ name: 'Moral Orel', highlight: true, notes: 'With Sophia' },
						{ name: 'Quiet on Set: The Dark Side of Kids TV', notes: 'With Sophia' }
					]
				},
				{
					date: 2023,
					items: [
						{ name: 'School Babysitters', notes: 'On Crunchyroll; with Sophia' },
						{
							name: 'American Born Chinese',
							notes: 'On Disney+; with Sophia',
							finishDate: new TemporalPartialDate(2023, 6)
						},
						{ name: 'Atypical' }
					]
				},
				{ date: 2020, items: [{ name: 'Silicon Valley', highlight: true }] },
				{
					date: undefined,
					items: [
						{ name: 'Grand Army' },
						{
							name: 'Attack on Titan',
							notes: 'On Hulu; up to season 3'
						},
						{ name: 'The Pacific', highlight: true },
						{ name: 'Band of Brothers', highlight: true },
						{ name: 'Last Chance High', authors: ['Vice'] },
						{ name: 'America: The Story of Us' },
						{
							name: 'Battlefield',
							url: 'https://www.youtube.com/playlist?list=PL8hNHC9nbLlwpq5bbCkcODDmAXXFfuSKZ',
							thoughts: `This series was quite a formative part of my childhood.`
						}
					]
				}
			]
		},
		{
			category: 'Talks',
			description: `I love a good technical presentation.`,
			lists: [
				{
					date: undefined,
					items: [
						{
							name: 'Rap Theory & Practice: an Introduction',
							authors: ['Lupe Fiasco'],
							url: 'https://www.youtube.com/watch?v=zBHRsYhYb-o'
						},
						{
							name: 'Web Without Walls',
							authors: ['Dan Abramov'],
							url: 'https://www.youtube.com/watch?v=F1sJW6nTP6E'
						},
						{
							name: 'Rethinking reactivity',
							authors: ['Rich Harris'],
							highlight: true,
							url: 'https://www.youtube.com/watch?v=AdNJ3fydeao'
						},
						{
							name: 'Computer, build me an app',
							authors: ['Rich Harris'],
							url: 'https://www.youtube.com/watch?v=qqt6YxAZoOc'
						},
						{
							name: 'The beauty of data visualization',
							authors: ['David McCandless'],
							url: 'https://www.youtube.com/watch?v=5Zg-C8AAIGg'
						},
						{
							name: 'What the heck is the event loop anyway?',
							authors: ['Philip Roberts'],
							url: 'https://www.youtube.com/watch?v=8aGhZQkoFbQ'
						},
						{
							name: 'Design is a Search Problem',
							authors: ['Mike Bostock'],
							highlight: true,
							url: 'https://www.youtube.com/watch?v=fThhbt23SGM'
						}
					]
				}
			]
		},
		{
			category: 'Papers',
			description: `This is a list of papers I read in my college courses that have stuck with me.`,
			lists: [
				{
					date: undefined,
					items: [
						{ name: 'Humanities Approaches to Graphical Display', authors: ['Johanna Drucker'] },
						{
							name: 'Anti-Semitism as Skill: Rudolf Virchow’s “Schulstatistik” and the Racial Composition of Germany',
							authors: ['Andrew Zimmerman']
						},
						{
							name: 'Situated Knowledges: The Science Question in Feminism and the Privilege of Partial Perspective',
							authors: ['Donna Haraway']
						}
					]
				}
			]
		},
		{
			category: 'Journalism',
			description: `I consume a lot of journalism on the day-to-day. This is a short list of work that include important reporting and unique visual (and other multimedia) concepts.`,
			lists: [
				{
					date: undefined,
					items: [
						{
							name: 'He’s dying. She’s pregnant',
							authors: [
								'Ariana Eunjung Cha',
								'Drea Cornejo',
								'Jahi Chikwendiu',
								'Dan Keating',
								'Julia Wall'
							],
							url: 'https://wapo.st/3LijDEa',
							notes: 'From The Washington Post'
						},
						{
							name: 'The Blast Effect',
							authors: ['Nick Kirkpatrick', 'Atthar Mirza', 'Manuel Canales'],
							url: 'https://wapo.st/4pYrs15',
							notes: 'From The Washington Post'
						},
						{
							name: 'The Firefighter With O.C.D. and the Vaccine He Believed Would Kill Him',
							authors: ['Joseph Goldstein'],
							url: 'https://www.nytimes.com/2025/04/17/nyregion/firefighter-mental-health-ocd.html?unlocked_article_code=1.AFA.GV9H.ZmCU7wEc3HDd&smid=url-share',
							notes: 'From The New York Times'
						},
						{
							name: 'The Militia and the Mole',
							authors: ['Joshua Kaplan'],
							url: 'https://www.propublica.org/article/ap3-oath-keepers-militia-mole',
							notes: 'From ProPublica'
						},
						{
							name: 'The Good Whale',
							authors: ['The New York Times'],
							url: 'https://www.nytimes.com/interactive/2024/podcasts/serial-good-whale.html'
						},
						{
							name: 'The Deserter',
							authors: ['Sarah A. Topol'],
							url: 'https://www.nytimes.com/2024/09/21/podcasts/russia-ukraine-deserter-audio.html',
							notes: 'From The New York Times'
						},
						{
							name: 'Searching for Maura',
							authors: ['Claire Healy', 'Nicole Dungca', 'Ren Galeno'],
							url: 'https://wapo.st/3N6ObJz',
							notes: 'From The Washington Post'
						},
						{
							name: 'More than 1,800 congressmen once enslaved Black people. This is who they were, and how they shaped the nation.',
							authors: ['Julie Zauzmer Weil', 'Adrián Blanco Ramos', 'Leo Dominguez'],
							url: 'https://wapo.st/4jdw0hk',
							notes: 'From The Washington Post'
						},
						{
							name: 'Machine Bias',
							authors: ['Julia Angwin', 'Jeff Larson', 'Surya Mattu', 'Lauren Kirchner'],
							url: 'https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing',
							notes: 'From ProPublica'
						},
						{
							name: 'How does ‘Hamilton,’ the non stop, hip-hop Broadway sensation tap rap’s master rhymes to blur musical lines?',
							authors: ['Joel Eastwood', 'Erik Hinton'],
							thoughts: `This page unfortunately no longer works due to digital decay, 
							but I remember spending a lot of time typing my own (in hindsight, nonsensical) 
							multisyllabic rhyme schemes into the interactive element at the end of the page. 
							I often attribute the start of my interest in pursuing a journalism career to 
							interfacing with COVID-19 coverage in 2020, but perhaps I should really be 
							attributing this piece.`,
							url: 'https://graphics.wsj.com/hamilton/',
							notes: 'For The Wall Street Journal'
						}
					]
				}
			]
		},
		{
			category: 'Text',
			description: 'Essays, short stories and other written work.',
			lists: [
				{
					date: 2026,
					items: [
						{
							name: 'Liberté, égalité, artificialité',
							authors: ['Jake Glasgow'],
							startDate: new TemporalDate(2026, 9, 3),
							finishDate: new TemporalDate(2026, 9, 3),
							url: 'https://harperreview.com/liberte-egalite-artificialite/',
							thoughts: `Well presented. Is there something about humans being
							able to have true original thoughts? Can I really say that I’ve 
							had an original thought, or be able to say for certain that a 
							thought from an LLM is not original? Very squishy.`,
							notes: 'From The Harper Review Vol. IV, no. 1; copy gifted by Emily'
						},
						{
							name: 'I, me, mine',
							authors: ['Olivia Curran'],
							startDate: new TemporalDate(2026, 8, 27),
							finishDate: new TemporalDate(2026, 9, 2),
							url: 'https://harperreview.com/i-me-mine/',
							thoughts: `I love the word bespoke. I use it often in my work to 
							describe custom-built stories. Consumption, when curated by 
							algorithms, is an easy yet mostly lonely venture. Sure, my friends
							and I might share some overlap in our algorithmic “taste,” but 
							there’s no true depth to it. What’s the value in making taste
							more convenient, in engineering it? Seek from a (local) who 
							instead of an (online) what. I enjoyed listening to an <a target="_blank" href="https://youtu.be/f4KgyG-AuAo?si=x3dMS7_rfUmSlSa2">episode</a> of 
							The Vergecast that dealt with similar themes; it was framed in 
							response to Mark Zuckerberg’s AI manifesto.`,
							notes: 'From The Harper Review Vol. IV, no. 1; copy gifted by Emily'
						},
						{
							name: 'Disaffected democracy',
							authors: ['Emma Schmidt'],
							startDate: new TemporalDate(2026, 8, 27),
							finishDate: new TemporalDate(2026, 8, 31),
							url: 'https://harperreview.com/disaffected-democracy/',
							thoughts: `I don’t think I ever got the memo that we shouldn’t 
							discuss politics or religion with family. My father, and some 
							extended family, are quite political. It’d usually end in 
							frustration, by all parties, plagued by my inadequate Fuzhounese 
							language skills (or my family’s English) What difference would 
							Hannah Arendt’s “council system,” have when compared to modern 
							American politics, when large swaths of the population are already
							not participating in public life? The crux is less so about any 
							given system but a person’s focus on their private welfare, over a
							communal welfare or participation. If the collective cared for
							more than just the private life, then maybe a viable council 
							system (or something of the sort) would naturally emerge.`,
							notes: 'From The Harper Review Vol. IV, no. 1; copy gifted by Emily'
						},
						{
							name: 'Nietzsche’s basilisk',
							authors: ['Liam Eifert'],
							startDate: new TemporalDate(2026, 8, 27),
							finishDate: new TemporalDate(2026, 8, 30),
							url: 'https://harperreview.com/nietzsches-basilisk/',
							thoughts: `Is David Foster Wallace’s search for some meaningful or 
							serious entertainment a form of suffering? Wallace treated 
							entertainment as a matter of life and death, never quite finding
							something important enough to pay attention to, to suffer for. 
							Cesare Pavese, “[d]evoid of the rhythms of daily life” in an 
							ascetic pursuit, also committed suicide. Perhaps both found death
							as the ultimate form of suffering. It clicked after a couple of 
							reads that Susan Sontag’s Camp is the same word “camp” that was so 
							pervasive a couple of years ago. I feel I can finally appreciate 
							the meaning.`,
							notes: 'From The Harper Review Vol. IV, no. 1; copy gifted by Emily'
						},
						{
							name: 'Galatea and Claude',
							authors: ['Hannah Mayerfield'],
							startDate: new TemporalDate(2026, 8, 15),
							finishDate: new TemporalDate(2026, 8, 27),
							url: 'https://harperreview.com/galatea-and-claude/',
							thoughts: `So you’re telling me Claude is a performative male? 
							There’s value to the safety of rehearsal, but maybe we’ve become
							too obsessed with perfecting practice that we forget to do the
							real thing.`,
							notes: 'From The Harper Review Vol. IV, no. 1; copy gifted by Emily'
						},
						{
							name: 'Something to do with being entertained',
							authors: ['Charlie Phelan'],
							startDate: new TemporalDate(2026, 8, 15),
							finishDate: new TemporalDate(2026, 8, 15),
							url: 'https://harperreview.com/something-to-do-with-being-entertained/',
							notes: 'From The Harper Review Vol. IV, no. 1; copy gifted by Emily',
							thoughts: `I found the writing accessible, even though I haven’t
							read David Foster Wallace’s work. He was right to treat 
							“existentially unsatisfying pleasure” as a matter of life and 
							death. The infinite scroll is a chance to turn my brain off. 
							I think us not wobbly-eyed, drug-addicted newborns. Even if we 
							were, the film ends (the infinite scroll is not quite infinite)
							and the newborn grows. It’s a skill to know how to turn my brain
							back on, how to make death temporary. Indulgance, in moderation, 
							works for me. I write this a day after I play Minecraft until 3 in
							the morning. Minecraft is not crack cocaine. Nor is a reel. But I 
							do fear, as Wallace and Phelan do, that it’s become easier to 
							indulge in too much slop. I pay attention to more than 
							entertainment; I am more than this consumption page. Perhaps 
							Phelan regards entertainment in a more base form. Regardless, 
							there are fulfilling forms of pleasure, things to pay attention 
							to, entertainment, et cetera. In eating food (quite literally 
							nourishing!), in relationships, in love, in Maslow’s, in doing 
							taxes, in work, in the otherwise mundane aspects of being human.`
						},
						{
							name: 'Terms and Conditions',
							authors: ['Daniel Lefferts'],
							startDate: new TemporalDate(2026, 8, 4),
							finishDate: new TemporalDate(2026, 8, 4),
							thoughts: `Groups: do they ever survive?`,
							notes: 'From The Yale Review; recommended by Josh',
							url: 'https://yalereview.org/article/daniel-lefferts-terms-and-conditions'
						},
						{
							name: 'There Will Come Soft Rains',
							authors: ['Ray Bradbury'],
							startDate: new TemporalDate(2026, 8, 4),
							finishDate: new TemporalDate(2026, 8, 4),
							highlight: true,
							notes: 'Recommended by Irena',
							thoughts: `Technology will not save us. Bradbury’s smart house — 
							one that can cook, clean, try to put out a fire — is not yet here. 
							Even if it were, it will never fully adapt to or know our 
							circumstance. The home in Allendale carries on despite the
							apocalypse, the same way an algorithm might continue their work on
							our social media accounts after a death. Technology will not save
							itself. There is no meaning to technology without the person
							maintaining it, the person using it. It merely exists to rust into
							oblivion. We may destroy ourselves, with technology. 
							Yet, the sun still rises on August 5.`
						}
					]
				},
				{
					date: 2025,
					items: [
						{
							name: 'Last Boys at the Beginning of History',
							authors: ['Mana Afsari'],
							url: 'https://thepointmag.com/politics/last-boys-at-the-beginning-of-history/',
							notes: 'From The Point; recommended by Emily'
						},
						{
							name: 'ChatGPT Is a Gimmick',
							authors: ['Jonathan Malesic'],
							url: 'https://hedgehogreview.com/web-features/thr/posts/chatgpt-is-a-gimmick',
							startDate: new TemporalDate(2025, 5, 22),
							finishDate: new TemporalDate(2025, 5, 22),
							notes: 'From The Hedgehog Review; recommended by Irena'
						},
						{
							name: 'The Worst Magazine In America',
							authors: ['Nathan J. Robinson'],
							url: 'https://www.currentaffairs.org/news/the-worst-magazine-in-america',
							startDate: new TemporalDate(2025, 4, 8),
							finishDate: new TemporalDate(2025, 4, 8),
							notes: 'From Current Affairs; recommended by Irena'
						},
						{
							name: 'AI: The New Aesthetics of Fascism',
							authors: ['Gareth Watkins'],
							url: 'https://newsocialist.org.uk/transmissions/ai-the-new-aesthetics-of-fascism/',
							notes: 'From New Socialist; recommended by Irena',
							startDate: new TemporalDate(2025, 4, 1),
							finishDate: new TemporalDate(2025, 4, 1)
						},
						{
							name: 'Surely You’re a Creep, Mr. Feynman',
							authors: ['Leila McNeill'],
							url: 'https://thebaffler.com/outbursts/surely-youre-a-creep-mr-feynman-mcneill',
							notes: 'From The Baffler'
						},
						{
							name: 'The Anti-Social Century',
							authors: ['Derek Thompson'],
							url: 'https://www.theatlantic.com/magazine/archive/2025/02/american-loneliness-personality-politics/681091/',
							notes: 'From The Atlantic'
						},
						{
							name: 'The Agony of Texting With Men',
							authors: ['Matthew Schnipper'],
							url: 'https://www.theatlantic.com/family/archive/2025/01/men-texting-men-loneliness/681076/',
							notes: 'From The Atlantic'
						}
					]
				},
				{
					date: 2024,
					items: [
						{
							name: 'The “Blob” Is Furious About Gaza. But That’s Not Enough.',
							authors: ['Josef Burton'],
							url: 'https://www.thenation.com/article/world/blob-gaza-biden-blinken/',
							startDate: new TemporalDate(2024, 12, 20),
							finishDate: new TemporalDate(2024, 12, 20),
							notes: 'From The Nation; recommended by Irena'
						}
					]
				},
				{
					date: 2020,
					items: [
						{
							name: 'The Ones Who Walk Away from Omelas',
							finishDate: new TemporalDate(2020, 3, 15),
							authors: ['Ursula K. Le Guin'],
							notes: 'Recommended by Yaru'
						}
					]
				}
			]
		}
	];

	onMount(() => {
		const hash = page.url.hash;

		if (data.find((d) => d.category.toLowerCase().replaceAll(' ', '-') === hash.slice(1))) {
			return;
		}

		if (hash.length) {
			const details = document.querySelector<HTMLDetailsElement>(`${hash} details`);
			if (details === null) {
				return;
			}

			details.open = true;
		}
	});
</script>

{#snippet authors(list: Array<string>)}
	{#if list.length === 0}
		{null}
	{:else if list.length === 1}
		{list.at(0)}
	{:else if list.length === 2}
		{list.at(0)} and {list.at(1)}
	{:else}
		{list.at(0)}, {@render authors(list.slice(1))}
	{/if}
{/snippet}

{#snippet dateStarted(date: TemporalDate | TemporalPartialDate)}
	{@const preposition = date.partial ? 'in' : 'on'}
	<div class="extra date">
		Started {preposition}
		{date}
	</div>
{/snippet}

{#snippet dateFinished(
	date: TemporalDate | TemporalPartialDate,
	category: string,
	startedOnDifferentDate: boolean
)}
	{@const preposition = date.partial ? 'in' : 'on'}
	<div class="extra date">
		{#if category === 'Books' || category === 'Shows' || category === 'Text' || startedOnDifferentDate}Finished
			{preposition}
		{:else if category === 'Theater' || category === 'Film'}Watched {preposition}
		{/if}
		{date}
	</div>
{/snippet}

{#snippet dateConsumed(date: TemporalDate | TemporalPartialDate, category: string)}
	{@const preposition = date.partial ? 'in' : 'on'}
	<div class="extra date">
		{#if category === 'Books' || category === 'Text'}Read {preposition}
		{:else if category === 'Theater' || category === 'Film' || category === 'Shows'}Watched {preposition}
		{/if}
		{date}
	</div>
{/snippet}

{#snippet title(item: Item)}
	{@const t = `${item.name}${item.year === undefined ? '' : ` (${item.year})`}`}
	<div class:highlight={item.highlight}>
		{#if item.url}
			<a href={item.url} target="_blank">{t}</a>
		{:else}
			<span>{t}</span>
		{/if}
	</div>
{/snippet}

{#snippet dates(item: Item, category: string)}
	{#if item.startDate !== undefined && item.finishDate !== undefined && item.startDate.toString() === item.finishDate.toString()}
		<div class="dates">
			{@render dateConsumed(item.finishDate, category)}
		</div>
	{:else if item.startDate || item.finishDate}
		<div class="dates">
			{#if item.startDate}
				{@render dateStarted(item.startDate)}
			{/if}
			{#if item.finishDate}
				{@render dateFinished(
					item.finishDate,
					category,
					item.startDate !== undefined && item.startDate !== item.finishDate
				)}
			{/if}
		</div>
	{/if}
{/snippet}

<main>
	<hgroup>
		<h1><a href="/">Eric Lau</a></h1>
		<p>My consumption, and a <a href="/common">commonplace</a>.</p>
	</hgroup>
	<div style="display: grid; gap: 1.25rem;">
		{#each data as { category, description, lists }}
			<section id={category.toLowerCase().replaceAll(' ', '-')}>
				<hgroup>
					<h2>{category}</h2>
					<b class="count">{lists.flatMap((d) => d.items).length}</b>
				</hgroup>
				{#if description}
					<p class="description">{description}</p>
				{/if}
				<div style="display: grid; gap: 0.75rem;">
					{#each lists.filter((list) => list.items.length > 0) as { date, items }, i}
						<section>
							{#if date === undefined}
								{#if i > 0}
									<hgroup>
										<h3>More</h3>
										<small class="count">{items.length}</small>
									</hgroup>
								{/if}
							{:else}
								<hgroup>
									<h3>{date}</h3>
									<small class="count">{items.length}</small>
								</hgroup>
							{/if}
							<ul>
								{#each items as item}
									{@const id = `${category.toLowerCase()}-${item.name
										.normalize('NFD')
										.replace(/[\u0300-\u036f]/g, '')
										.replaceAll(/\W/g, '-')
										.toLowerCase()}${item.year === undefined ? '' : `-${item.year}`}`}
									<li class="item" {id}>
										{#if !item.thoughts}
											<div class="list-content">
												{@render title(item)}
												{#if item.authors}
													<div class="extra authors">
														by {@render authors(item.authors)}
													</div>
												{/if}
												<div class="extra-container">
													{@render dates(item, category)}
													{#if item.notes}
														<div class="extra note">{item.notes}</div>
													{/if}
												</div>
											</div>
										{:else}
											<div class="list-content">
												<details
													ontoggle={(e) => {
														const details = e.target as HTMLDetailsElement;

														if (details.open) {
															goto(`/consume#${id}`);
														} else {
															goto('/consume', { shallow: true });
														}
													}}
												>
													<summary>
														<div class="list-content">
															{@render title(item)}
														</div>
														{#if item.authors}
															<div class="extra authors">
																by {@render authors(item.authors)}
															</div>
														{/if}
													</summary>
													<div class="list-content">
														{#if item.thoughts}
															<div class="extra">{@html item.thoughts}</div>
														{/if}
													</div>
												</details>
												<div class="extra-container">
													{@render dates(item, category)}
													{#if item.notes}
														<div class="extra note">{item.notes}</div>
													{/if}
												</div>
											</div>
										{/if}
									</li>
								{/each}
							</ul>
						</section>
					{/each}
				</div>
			</section>
		{/each}
	</div>
	<nav>
		<div style="font-family: var(--font-sans); font-size: 0.925rem;">
			<div style="display: inline-flex; column-gap: 0.5rem; row-gap: 0.375rem;">
				<div style="flex-shrink: 0;">Jump to:</div>
				<div style="display: inline-flex; column-gap: 0.375rem; row-gap: 0.25rem; flex-wrap: wrap;">
					{#each data as { category }}<a href="#{category.toLowerCase().replaceAll(' ', '-')}"
							>{category}</a
						>{/each}
				</div>
			</div>
		</div>
	</nav>
</main>

<style>
	main {
		display: grid;
		gap: 1.25rem;

		max-width: 75ch;
		width: 100%;
		margin: auto;

		padding: 0.25rem 0.75rem;
		box-sizing: border-box;
		position: relative;
	}

	nav {
		position: sticky;
		bottom: 0;
		z-index: 1;
		background: var(--color-secondary);
		padding: 8px 0;
		box-sizing: content-box;
	}

	main > div > section {
		position: relative;
		display: grid;
		gap: 0.375rem;
	}

	main section section {
		display: grid;
		gap: 0.5rem;
	}

	main section hgroup {
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-family: var(--font-sans);
	}

	main section hgroup:has(h2) {
		position: sticky;
		top: 0;
		background-color: var(--color-secondary);
		padding-bottom: 0.125rem;
	}

	h1 {
		margin: 0;
		font-family: var(--font-headline);
		color: var(--color-headline);
		letter-spacing: 0.01ch;
		font-size: 3rem;
		font-weight: 300;
	}

	h2,
	h3 {
		margin: 0;
		text-transform: uppercase;
		font-family: var(--font-sans);
		font-weight: 600;
	}

	p {
		font-size: 1.25rem;
		line-height: 1.4375rem;
		margin: 0;
	}

	ul {
		margin: 0;
		text-wrap: pretty;
		font-family: var(--font-serif);
		font-size: 1.25rem;
		line-height: 1.4375rem;
		list-style-type: none;
		padding-left: 1.25rem;
		display: grid;
		gap: 0.5rem;
	}

	li:not(:has(details)) {
		list-style-type: '•  ';
	}

	details[open],
	.list-content {
		display: grid;
		gap: 0.25rem;
	}

	summary {
		list-style-position: outside;
		color: var(--color-primary);
		list-style-type: '+ ';
	}

	summary:hover {
		cursor: pointer;
	}

	details[open] summary {
		list-style-type: '− ';
	}

	li .extra {
		line-height: 1.25rem;
		font-family: var(--font-sans);
		color: var(--color-neutral);
		font-size: 0.925rem;
		text-wrap: pretty;
	}

	:global(.extra:has(div)) {
		display: grid;
		gap: 0.25rem;
	}

	li .note,
	li .date {
		font-size: 0.825rem;
		line-height: 1rem;
	}

	li .authors {
		font-size: 1rem;
	}

	li .highlight span,
	li .highlight a {
		background-color: var(--color-highlight);
		color: var(--color-secondary);
		padding: 0 0.25rem;
		-webkit-box-decoration-break: clone;
		box-decoration-break: clone;
	}

	small {
		font-size: 1rem;
	}

	a {
		color: var(--color-primary);
		text-decoration: none;
	}

	li a,
	nav a {
		text-decoration-line: underline;
		text-decoration-thickness: 1px;
		text-underline-offset: 3px;
		text-decoration-color: var(--color-primary);
	}

	hgroup p a {
		color: var(--color-highlight);
		text-underline-offset: 3px;
		text-decoration-thickness: 1.25px;
		text-decoration-line: underline;
		transition: color 125ms linear;
		letter-spacing: 0.05ch;
		word-spacing: -0.125ch;
	}

	hgroup p a:hover,
	hgroup p a:focus,
	hgroup p a:active {
		color: var(--color-primary-active);
	}

	li .highlight a {
		text-underline-offset: 2px;
		text-decoration-color: var(--color-secondary);
	}

	nav a {
		text-underline-offset: 4px;
	}

	.count {
		font-family: var(--font-sans);
	}

	h1 a {
		color: var(--color-headline);
	}

	.dates {
		display: flex;
		flex-direction: column;
		row-gap: 0.125rem;
	}

	.item {
		scroll-margin: 32px;
	}

	.description {
		font-size: 1.125rem;
		line-height: 1.25rem;
		text-wrap: pretty;
	}

	.extra-container {
		display: grid;
		gap: 0.125rem;
	}

	.extra :global(a) {
		color: var(--color-primary);
		text-underline-offset: 2px;
	}
</style>
