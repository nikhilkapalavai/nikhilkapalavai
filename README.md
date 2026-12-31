# Hi, I'm Nikhil

I'm a Data Science student at the University of Georgia, graduating in May 2028.

**I'm looking for a Summer 2027 internship in data science, machine learning or software engineering.**

## Projects

### [Autonomous rover](https://github.com/nikhilkapalavai/autonomous-rover)

An indoor robot, in simulation so far, that maps rooms with lidar, steers around moving obstacles, follows a person and takes typed commands such as "go to the desk, then come back".

**Result:** in 300 busy rooms it had never seen, the project's own planner reached the goal without a collision 99.3% of the time. Nav2, the standard ROS 2 navigation software, managed 92.0%. The planner estimates how obstacles are moving and this Nav2 setup does not, which probably explains most of the gap.

<img src="https://raw.githubusercontent.com/nikhilkapalavai/autonomous-rover/main/docs/media/avoid.gif" alt="Simulated rover crossing a room while orange obstacles move around it" width="420">

`ROS 2` `Python` `Webots` `SLAM` `motion planning` `conformal prediction`

### [Old Milton Parkway](https://github.com/nikhilkapalavai/old-milton-parkway-ie-study) · [live site](https://nikhilkapalavai.github.io/old-milton-parkway-ie-study/)

Georgia is widening a road in Alpharetta from four lanes to six. Would better signal timing have been enough? I rebuilt the road in a traffic simulation from the state's scanned engineering reports and optimized the signals for both versions.

**Result:** timing alone was not enough. Six lanes cut average delay in the 2027 morning rush by 35%, from 109 to 71 seconds per vehicle. I ran 1,457 simulated hours of traffic to compare the designs.

`Python` `SUMO` `OCR` `optimization` `React` `TypeScript` `GitHub Actions`

### [Alpharetta Traffic Simulation](https://github.com/nikhilkapalavai/alpharetta-traffic-simulation)

How busy will GA 400 be in the next few hours, and which mornings will jam? I trained a forecasting model on a year of real hourly traffic counts, along with weather forecasts, school calendars and concerts.

**Result:** two hours ahead, its error was 18% lower than the best simple method, tested on nine months it had not seen. The project also has a small neural network that counts vehicles in live traffic camera pictures. On 15 cameras it had never seen, it came within 2.4 vehicles of a much larger detector.

`Python` `SQL` `LightGBM` `PyTorch` `DuckDB` `computer vision`

### [Guardian](https://github.com/kolavihaan4/Guardian-app-spaceapps-2026) · team project, NASA Space Apps Challenge 2026

A prototype health-monitoring website for astronauts. I worked on the ultrasound models, which outline the heart and the jugular vein, and on the server that runs them.

**Result:** the heart model estimates ejection fraction, a measure of how well the heart pumps, with an average error of 6.0 percentage points. Calculating it directly from the outlines gives 9.2. Both were cross-validated on the same 442 patients.

`PyTorch` `scikit-learn` `image segmentation` `cross-validation` `Docker`

### [EV charging analytics](https://github.com/nikhilkapalavai/ev-charging-analytics)

Why do fast chargers fail in summer, and did a new pricing plan work? I cleaned and analyzed 217,000 charging sessions from a simulated network of 130 chargers.

**Result:** one charger model overheats, failing on 28% of attempts at 95°F or hotter against 9% below 80°F. That costs about $86,000 a year, mostly in repairs.

`SQL` `SQLite` `pandas` `NumPy` `Matplotlib`

## Hackathons and team projects

- **[UnderPressure](https://github.com/ethernetvan/UnderPressure)** won the Presage track at Hacklytics 2026 (Georgia Tech). It's a zombie game that gets easier or harder based on the player's pulse, breathing and facial expression.
- **[BuildBuddy AI](https://github.com/nikhilkapalavai/UGA-Hacks11)** (UGAHacks 11) picks PC parts for a budget. One AI agent drafts the build, a second looks for problems and a third fixes them. Built with FastAPI, Next.js, Gemini and Vertex AI Search.
- **[Semantic Course Map](https://ugacogsci.github.io/semantic-course-map/)** is the UGA Cognitive Science Club's interactive map of 14,000 UGA courses, with Orion, a chatbot that recommends classes.

## Skills

- **Languages:** Python, SQL, R, JavaScript, TypeScript
- **Data science and machine learning:** pandas, NumPy, scikit-learn, XGBoost, PyTorch, Matplotlib, Seaborn, Jupyter
- **Data platforms:** PostgreSQL, SQLite, Databricks, Snowflake
- **AI and applications:** LangChain, Vertex AI, FastAPI, React, Docker, GitHub Actions
- **Robotics:** ROS 2, Nav2, Webots
