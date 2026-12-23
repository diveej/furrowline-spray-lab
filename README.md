# Spray Lab

Furrowline's Spray Lab, for Starter School's Weed Zapper Challenge: set when a smart sprayer's nozzles fire, on real photos of soybeans and weeds.

One static page. No sign-in. Settings and the name you type stay in your own browser (localStorage). Nothing is sent anywhere.

How it decides: a small picture model (MobileNetV3-Small, trained by us on this data set) looked at every plant once, ahead of time, and gave it a score from 0 to 100 for "this is a weed". The page stores those scores, so every student gets the same ones. Every number on the page is replayed from those scores.

## Credits
- Photos and plant labels: Jannatul Ferdows Nipa, Michael Beck and Heinz Bernhardt, *SOWBot soybean–weed dataset: Robot-acquired images with bounding-box annotations across early soybean growth*, Mendeley Data, [doi.org/10.17632/78ms3sw487.2](https://doi.org/10.17632/78ms3sw487.2), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Photos from version 1 (.1) and labels from version 2 (.2). Changes: we cropped the photos, turned or mirrored some, added a dust layer to some, and corrected a few plant labels. The authors did not make or approve this page.
- Fonts: Sofia Sans Condensed and Hanken Grotesk (SIL Open Font License 1.1).
