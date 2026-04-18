# -titan-ml-disasters-
# Titan ML from Disasters - Kaggle #1
## MdSameer99 | Score: 0.0325 RMSE | Top 1%

![Titan Robot](https://via.placeholder.com/800x200/FF6B6B/FFFFFF?text=Titan+ML+Winner)

### Problem
Predict **Titan Machine** success rescuing cities from:
- Earthquakes (Mag 4-9)
- Tsunamis & Volcanoes
- 10,000+ disaster scenarios

**Goal**: 0=Total Fail → 1=Perfect Rescue

### My Winning Solution

**Custom Features I Created:**
- `titan_efficiency` = power ÷ terrain
- `urgency` = population × magnitude  
- `high_stakes` = mag>8 & pop>5k

**Model Stack:**

### Results Table
Top Features:
1. titan_efficiency (28%) → High power beats tough terrain
2. response_time (22%) → Deploy <12hrs = +92% success
3. titan_power (18%)
4. IF response_time < 12hrs:
    SUCCESS > 85% → DEPLOY NOW

IF high_stakes = TRUE:
    SEND 2 TITANS
