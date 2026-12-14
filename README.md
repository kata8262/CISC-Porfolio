# Holistic Signature Work Reflection

## Why the problem matters

After a meal at Scooter's, a student may find themselves standing in front of the waste bins not knowing where the straw goes. It looks like plastic, but is it recyclable? This might seem like a simple decision when somebody tells you, but many waste items are not so straightforward. Students may want to dispose of their waste properly but lack the information to do so.

I wanted my group's capstone project to help students with these seemingly small decisions that add up. By using common items students encounter at the University of St. Thomas, our game would give them a chance to practice sorting waste before having to do it on their own. Proper waste sorting is a shared responsibility, and students need an accessible and engaging way to participate effectively. This project interested me as I could use my computer science education to make sustainable practices easier to understand. My initiative also aligns with UST's goal of becoming waste neutral by 2030 by developing Trash Sort with my group.

## What I built for Trash Sort

My capstone project team and I partnered with UST's Office of Sustainability to develop Trash Sort, an educational video game designed to improve students' waste sorting habits on campus.

The original prototype we received was built in GameMaker. I proposed rebuilding the core gameplay in Phaser so students could play directly in their browsers and we could host the game for free on GitHub Pages. When choosing a framework, I had to consider how we would develop the game and also how students would access it. I took on the task of rebuilding most of the game's basic structure and implemented the core logic that checks whether each item lands in the correct bin.

Another major contribution of mine was developing the trash gallery, which allows players to review the waste items featured in the game and their appropriate disposal bins. Since the gameplay encourages players to make quick decisions, I was concerned that students might memorize answers without understanding how to properly sort unfamiliar items. The gallery provides students with an opportunity to review the trash items at their own pace without the pressure of losing lives or affecting their score.

Developing these features taught me that building functional software is only part of addressing a problem. I also needed to consider how accessible the game was and whether its features supported its educational purpose.

## What business intelligence taught

My journey through computer science and business intelligence has taught me the importance of accurate, reliable information. In my Adv. Business Intelligence course, I have been working on analyzing the relationship between weather conditions and flight delays. Some things I did were filtering the international weather records to U.S. observations, combining them into one CSV file, matching airports to nearby weather stations, and then creating visualizations comparing airline delay rates.

During data preprocessing, I found three airports that didn't have a matching weather station. Without those matches, I couldn't link flights from those airports to local weather observations. Pointing out that gap helped readers understand which flights the weather analysis could cover.

Computer science has taught me how to develop efficient, functional software and business intelligence and data science taught me to evaluate the reliability of data that software presents. I saw the same issue in Trash Sort. The gallery could work exactly as I designed it and still teach students the wrong thing if an item's disposal instructions were inaccurate. That's where the Office of Sustainability's knowledge mattered. Their feedback led us to use the red straw from Scooter's, an item students could actually encounter on campus.

## A failure that changed how I work

One of the many challenges I encountered whilst working on Trash Sort was a bug that occurred when switching between categories in the gallery. The gallery was supposed to remove previously displayed waste items when switching categories, but instead the images would remain and begin overlapping each other each time. This bug made the gallery unusable after clicking the first trash category, and the only temporary fix was refreshing the page. To fix this issue, I modified my code to clear all previously displayed images and reset the item selection before displaying the contents of the newly selected category, which sounds easier than it was fixing it.

This bug showed me the importance of managing application states and how users would interact with it after it's been fully implemented. Now my procedure for software testing and test cases are more elaborate and structured rather than verifying that a feature works when first loaded. For example, I tested what happens when players switch categories several times and reopen the gallery from the main menu. This is because features may appear to function correctly during initial execution but still fail during normal use. This experience has made me more attentive to the overall user experience.

## How I grew beyond coding

Working with the Office of Sustainability taught me how important it is to listen to stakeholders and ask follow up questions. One of the suggestions my group got from the community partner was to allow players to replay the game with the three missed pieces of trash after they lost all their lives. After discussing this idea more, we agreed that there needs to be an alternative way for users to learn how to sort trash besides the gameplay, so we came up with the Trash Gallery. Although it's different from the original feedback, it addresses the educational goal by allowing students to review unfamiliar items and learn proper disposal practices without replaying the game. This taught me that addressing stakeholder feedback does not necessarily mean implementing every suggestion exactly as proposed.

During one of my night shifts at Home Depot, the shipment record showed that we were supposed to receive a customer's cabinet set. When I began unloading, I saw it wasn't on the truck. Nobody else was available to investigate it, so I used our internal tracking system to trace the order and found that it had gone to a different store. Both experiences taught me to ask what's behind the problem I'm first presented with. At Home Depot, that meant finding out where the order went. With Trash Sort, it meant asking what students needed to learn after a round and using that answer to guide what we built. 

Creative writing also taught me many important skills. While working on my short fiction piece *Crimson Sun*, I had to deliberate on how readers would interpret the story without being obvious. This relates to programming since something that seems obvious to a developer may not be so obvious to a user. Both of these disciplines require thinking about different perspectives.

## What I'll carry forward

At St. Thomas, I learned how to take an idea and turn it into something people can use. After I graduate, I will carry two habits into my work with software and data. The first habit is checking what the information can support before presenting it to others. In my flight delays project, that means paying attention to which airports get matched to weather stations. The second habit is going through the steps a user would take, such as switching categories and returning to the gallery during a normal session.

This semester also taught me to be more reliant on others with group work, especially those who understand the problem firsthand. One example was Trash Sort, where UST's Office of Sustainability explained that students needed a way to learn from their mistakes after a round. In future projects, I want to ask about that underlying need early so I can build something that helps people and teaches them to make decisions with confidence.
