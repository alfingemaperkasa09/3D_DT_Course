# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** _your name_
**Date:** _submission date_

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [ ] **Track A – no programming:** the 5 initial exercises
- [x] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: _name of the exercise_

**Result**

![Exercise A1 result](figures/track-a/a1_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A2: _name of the exercise_

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A3: _name of the exercise_

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A4: _name of the exercise_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _name of the exercise_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/twin_twekkelerveld/Map%20Result.png)
![Exercise B1 3D result](figures/track-b/twin_twekkelerveld/3D%20Result.png)

[Code Folder](https://github.com/OWNER/REPOSITORY/tree/BRANCH/midterm/figures/track-b/starter_scripts/)

**Reflection**

- **What did you do?**
  _I have built a small digital twin of Twekkelerveld in Enschede using only open data. The result is one GeoPackage with one building table that combines three areas: energy (demand and rooftop PV), ecology (tree canopy), and mobility (bus stops and charging points). This was my first experience doing coding with Python, and thankfully it worked successfully._
- **What did you struggle with, and how did you solve it?**
  _I had an issue with a PROJ error in 04_ecology.py. Rasterio was using an old proj.db from PostgreSQL because my system pointed to it. This problem was consuming much time. I solved it by activating the twin-course environment from environment.yml, selecting that interpreter in VS Code, and clearing the PROJ_LIB and PROJ_DATA variables before running the script again. Moreover, I also thought 05_mobility.py had an error because it was slow, but it actually worked and wrote 2571 buildings, 34 bus stops, and 7 charging points to the GeoPackage._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Yes, it is very useful, and I will definitely use it in my final project. This exercise opened my eyes to what kind of data I can use directly. I now understand how open data from different providers can be joined into one building table, and how energy, ecology, and mobility can meet in one GeoPackage. I also learned to check the data in QGIS and to keep track of what each number means. For my final project, I will follow the same steps, collect open data, join it, and check where the data connects or does not connect._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/Sensor.png)


_[Code Folder](https://github.com/alfingemaperkasa09/3D_DT_Course/tree/main/midterm/figures/track-b/starter_scripts/)_

**Reflection**

- **What did you do?**
  _I made a simple digital twin using temperature data in Enschede from the open-source RIVM Samen data. I used free data that anyone can access, and it worked quite well._
- **What did you struggle with, and how did you solve it?**
  _At the beginning, I had some trouble because this was my first time writing in .html, .js, and .css files. It took me a long time to understand how they work together. I also got confused about why the display on the webpage was not updating. To solve this, I took my time to learn the code structure and fixed how the data updates on the web_
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Yes, I will definitely use the information I learned from this exercise for my final digital twin project. I think real-time and open-source data are key to making a digital twin model more realistic and cheap._
