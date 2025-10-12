# Monty Hall Problem Simulation
## Overview

In the Monty Hall problem, there are three doors:

* One door has a prize behind it.
* The other two doors have nothing.

You choose one door.
Then, the host opens another door that does not contain the prize.
You can either stay with your original choice or switch to the other unopened door.

This simulation runs the scenario many times and shows how often each strategy wins.

---

## How It Works

1. The prize is randomly placed behind one of three doors.
2. The player makes an initial random choice.
3. The host opens one of the remaining doors that does not have the prize.
4. Depending on the chosen strategy:

   * **Stay:** Keep the first choice.
   * **Switch:** Change to the other unopened door.
5. The program records whether the player wins.
6. The results are shown as a bar chart comparing the win rates.

---

## Requirements

Make sure you have Python 3 and the following packages installed:

```bash
uv pip install numpy matplotlib
```

---

## How to Run

1. Save the script as `main.py`.
2. Run it in a terminal or IDE:

```bash
python main.py
```

3. The program will run the simulation and display a bar chart with the results.

---

## Expected Results

After running the simulation, the approximate win rates should be:

* **Stay:** around 0.33
* **Switch:** around 0.67

This shows that switching doors gives a better chance of winning.
