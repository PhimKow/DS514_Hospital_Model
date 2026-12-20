# DS514-515_Data Science
## Hospital Beds Management Analysis
โครงการวิเคราะห์ข้อมูลการบริหารจัดการเตียงผู้ป่วยในโรงพยาบาล

### สมาชิกกลุ่ม
1.นายวิธิสรรค์ ธนากิจ รหัสนิสิต 69199160431  
2.นางสาวพิมพ์ชนก โกวิทเสถียรชัย รหัสนิสิต 69199160413  
3.นางสาวอันธิกา เต็มตันนา รหัสนิสิต 69199160429


# **1\. บทนำ (Introduction)**

    การบริหารจัดการเตียงผู้ป่วยในโรงพยาบาล (Hospital Bed Management) เป็นภารกิจสำคัญที่มีผลกระทบโดยตรงต่อคุณภาพบริการทางการแพทย์  
    การพยากรณ์ปริมาณความต้องการเตียงผู้ป่วยในรูปแบบอนุกรมเวลา (Time-series) ช่วยให้ผู้บริหารโรงพยาบาลและทีมจัดสรรทรัพยากรสามารถวางแผนรับมือล่วงหน้า   
    ลดปัญหาผู้ป่วยล้นแผนกหรือการปฏิเสธการรักษาได้อย่างมีประสิทธิภาพ

# **2\. วัตถุประสงค์ (Objectives)**
#### 1. พัฒนาและประเมินแบบจำลองพยากรณ์ความต้องการเตียงผู้ป่วย 

#### 2. ระบุปัจจัยหลัก (Key Drivers) ที่ส่งผลกระทบสูงสุดต่อความต้องการเตียงผู้ป่วย

#### 3. เปรียบเทียบและประเมินความเสถียรของแบบจำลองสำหรับข้อมูลอนุกรมเวลาขนาดเล็ก

#### เป้าหมายเชิงปฏิบัติงาน (SMART Objective):
    เพื่อช่วยผู้บริหารโรงพยาบาลวางแผนจัดสรรเตียง อัตรากำลังพยาบาล/แพทย์ และเวชภัณฑ์ล่วงหน้า   
    โดยตั้งเป้าลดค่าความคลาดเคลื่อนในการพยากรณ์ (Root Mean Squared Error - RMSE)  
    ให้ต่ำกว่าเกณฑ์อ้างอิง Baseline (Dummy Mean) มากกว่า 50%.

# **3\. แหล่งที่มาของข้อมูล (Data Source)**

### แหล่งข้อมูลหลัก: 
    ชุดข้อมูลการบริหารจัดการเตียงในโรงพยาบาลจากไฟล์ `Hospital Beds Management.xlsx` (Sheet: `services_weekly`).
    บันทึกข้อมูลรายสัปดาห์ของแผนกต่างๆ รวม **208 แถว 10 คอลัมน์**
    ref: https://www.kaggle.com/datasets/jaderz/hospital-beds-management

# **4\. Data Dictionary**
# Data Dictionary
(ประกอบด้วย 4 ตารางหลัก: `patients.csv`, `services_weekly.csv`, `staff.csv`, `staff_schedule.csv`)
#### ตารางที่ 1: `patients.csv` (ข้อมูลผู้ป่วย 1,000 ราย)
| ชื่อคอลัมน์ (Column Name) | ประเภทข้อมูล (Data Type) | คำอธิบาย (Description) | ค่าที่เป็นไปได้ / ช่วงข้อมูล (Values / Range) |
| :--- | :--- | :--- | :--- |
| `patient_id` | String | รหัสประจำตัวผู้ป่วย | `PAT-xxxxxxxx` |
| `name` | String | ชื่อ-นามสกุลผู้ป่วย | ชื่อผู้ป่วย |
| `age` | Integer | อายุของผู้ป่วย | 0 - 89 ปี |
| `arrival_date` | Date | วันที่เข้ารับการรักษา | 2025-01-02 ถึง 2025-12-31 |
| `departure_date` | Date | วันที่ออกจากโรงพยาบาล | 2025-01-06 ถึง 2026-01-13 |
| `service` | Categorical | แผนกที่เข้ารับการรักษา | `ICU`, `emergency`, `general_medicine`, `surgery` |
| `satisfaction` | Integer | คะแนนความพึงพอใจของผู้ป่วย | 60 - 99 คะแนน |
| `length_of_stay` | Integer (Created) | ระยะเวลาวันนอนโรงพยาบาล (คำนวณเพิ่ม) | 1 - 14 วัน |

#### ตารางที่ 2: `services_weekly.csv` (ข้อมูลเตียงและบริการรายสัปดาห์ 208 แถว)
| ชื่อคอลัมน์ (Column Name) | ประเภทข้อมูล (Data Type) | คำอธิบาย (Description) | ค่าที่เป็นไปได้ / ช่วงข้อมูล (Values / Range) |
| :--- | :--- | :--- | :--- |
| `week` | Integer | สัปดาห์ที่ของปี | 1 - 52 |
| `month` | Integer | เดือนที่ของปี | 1 - 12 |
| `service` | Categorical | แผนกที่ให้บริการ | `ICU`, `emergency`, `general_medicine`, `surgery` |
| `available_beds` | Integer | จำนวนเตียงว่างที่รองรับได้ | 8 - 74 เตียง |
| `patients_request` | Integer | จำนวนผู้ป่วยที่ร้องขอเข้าพัก | 5 - 388 ราย |
| `patients_admitted` | Integer | จำนวนผู้ป่วยที่รับเข้าพักจริง | 5 - 74 ราย |
| `patients_refused` | Integer | จำนวนผู้ป่วยที่ถูกปฏิเสธ | 0 - 363 ราย |
| `patient_satisfaction` | Integer | คะแนนความพึงพอใจเฉลี่ย | 60 - 99 คะแนน |
| `staff_morale` | Integer | คะแนนขวัญกำลังใจของบุคลากร | 31 - 99 คะแนน |
| `event` | Categorical | เหตุการณ์พิเศษที่เกิดขึ้นในสัปดาห์นั้น | `none`, `flu`, `donation`, `strike` |

#### ตารางที่ 3 & 4: `staff.csv` (110 แถว) และ `staff_schedule.csv` (6,552 แถว)
| ชื่อคอลัมน์ (Column Name) | ประเภทข้อมูล (Data Type) | คำอธิบาย (Description) | ค่าที่เป็นไปได้ / ช่วงข้อมูล (Values / Range) |
| :--- | :--- | :--- | :--- |
| `staff_id` | String | รหัสประจำตัวบุคลากร | `STF-xxxxxxxx` |
| `staff_name` | String | ชื่อ-นามสกุลบุคลากร | ชื่อบุคลากร |
| `role` | Categorical | ตำแหน่งงาน | `doctor`, `nurse`, `nursing_assistant` |
| `service` | Categorical | แผนกที่สังกัด | `ICU`, `emergency`, `general_medicine`, `surgery` |
| `present` | Binary | สถานะการเข้าเวรปฏิบัติงาน | `0` = ไม่ได้เข้าเวร, `1` = มาปฏิบัติงาน |

  ### ตัวแปรเป้าหมาย (Target Variable - y):
          
  ### ตัวแปรทำนาย (Features / Predictors - X):
  #### Continuous Features:
          available_beds: จำนวนเตียงที่พร้อมใช้งานในสัปดาห์นั้น (ค่าเฉลี่ย 30.35 เตียง)
          patient_satisfaction: คะแนนความพึงพอใจของผู้ป่วย (60 - 99 คะแนน)
          staff_morale: คะแนนขวัญและกำลังใจของบุคลากร 
  #### Categorical Features:
          week: สัปดาห์ที่ในรอบปี (1 - 52)
          month: เดือนที่ (1 - 12)
          service: ประเภทแผนกบริการ ได้แก่ emergency, general_medicine, surgery และอื่นๆ
          event: เหตุการณ์พิเศษ ได้แก่ none, flu (การระบาดโรคไข้หวัดใหญ่)

# **5\. การวิเคราะห์ข้อมูลเชิงสำรวจ (EDA)**
  ### การตรวจสอบคุณภาพข้อมูล: 
      ไม่พบค่าสูญหายในทุกคอลัมน์ (**Missing Values = 0**)
  ### การตรวจจับและจัดการ Data Leakage ตั้งแต่แรก: 
      ตรวจพบเงื่อนไข `patients_admitted + patients_refused == patients_request` เป็นจริง 100% ทุกแถว   
      เนื่องจาก `patients_admitted` (ผู้ป่วยที่ได้เข้าพัก) และ `patients_refused` (ผู้ป่วยที่ถูกปฏิเสธ)   
      เป็นข้อมูลที่เกิดขึ้นหลังจบสัปดาห์ จึงได้ทำการตัด 2 คอลัมน์นี้ออกตั้งแต่ขั้นตอน EDA เพื่อป้องกัน **Target Leakage**   
      เหลือข้อมูลสะอาด 8 คอลัมน์.
  ### การกระจายตัวของตัวแปรเป้าหมาย:
      `patients_request` มีลักษณะเบ้ขวา (Right-skewed, Skewness = 2.1873, Kurtosis = 7.01) จากช่วงที่เกิดการระบาดของโรคไข้หวัดใหญ่.
  ### ความสัมพันธ์ของตัวแปร (Correlation):
      ยอดคำขอเตียงมีความสัมพันธ์ทางบวกสูงเป็นพิเศษกับแผนกฉุกเฉิน (`service_emergency`) และช่วงเกิดเหตุการณ์ไข้หวัดใหญ่ (`event_flu`).

# **6\. Data Preprocessing**
  * Time-Series Sorting: จัดเรียงข้อมูลตามลำดับสัปดาห์และแผนก (week, service)
  * Feature Engineering (Lag / Rolling Feature): สร้างตัวแปร proper_rolling_3w ด้วยคำสั่ง .shift(1).rolling(3) เพื่อดึงเฉพาะค่าเฉลี่ยในอดีต (t-1, t-2, t-3) มาใช้ทำนาย ป้องกันการเกิด Temporal Data Leakage
  * Pipeline Integration: นำ StandardScaler สำหรับตัวแปรเชิงตัวเลข และ OneHotEncoder(drop='first') สำหรับตัวแปรหมวดหมู่ ใส่ไว้ใน Pipeline เพื่อให้ทำการ fit เฉพาะฝั่ง Training Set ป้องกัน Contamination Leakage
  * Data Splitting: Stratified 80/20 Split: แบ่งข้อมูลฝึกสอน 166 แถว (80%) และข้อมูลทดสอบ 42 แถว (20%) โดยรักษาสัดส่วนของประเภทแผนก (service) ให้เท่ากันทั้งสองฝั่ง
  * Time-based Split: ทดสอบการแบ่งตามลำดับเวลา (สัปดาห์ที่ 1–41 Train / สัปดาห์ที่ 42–52 Test) สำหรับตัวแปรอนุกรมเวลา

# **7\. การพัฒนาโมเดล (Model Development)**
โมเดลที่ใช้ในการศึกษา:
* Linear Regression (Baseline OLS - L9.1)
* Ridge Regression (L2 Regularization - L9.2 & L11)
* Lasso Regression (L1 Regularization - L9.2)
* Decision Tree Regressor (L10)2122Dummy Regressor (Mean & Median Baselines - L12)

### การปรับแต่ง Hyperparameter:
    Ridge Regression: ทดสอบค่า alpha ตั้งแต่ 10^{-4} ถึง 10^4 พบว่า Best alpha = 1.0 ให้ประสิทธิภาพบน Test Set ดีที่สุด
    Lasso Regression: ทดสอบค่า alpha พบว่าหากปรับค่า alpha 1000 ค่าน้ำหนัก Feature ทั้งหมดจะถูกบีบเป็น 0
    Decision Tree: ทดสอบความลึก max_depth (1 ถึง 15) พบว่า Best max_depth = 3 ช่วยควบคุมไม่ให้ต้นไม้เกิดภาวะ Overfitting
    
# **8\. การประเมินประสิทธิภาพของโมเดล**
    ดัชนีวัดผลหลัก (Main Metric): 
        Root Mean Squared Error (RMSE) เนื่องจากผู้ใช้งานหลักคือฝ่ายบริหารโรงพยาบาล การทำนายยอดผู้ป่วยต่ำกว่าความเป็นจริงส่งผลเสียร้ายแรง  
        (เตียงและบุคลากรไม่พอ) RMSE จะช่วยลงโทษความผิดพลาดก้อนใหญ่ได้อย่างเหมาะสม
    ดัชนีวัดผลสนับสนุน (Support Metric):
        R-squared (R^2) Score เพื่อวัดสัดส่วนความแปรปรวนที่โมเดลอธิบายได้

# **9\. ผลการทดลอง (Results)**
  ### ตารางเปรียบเทียบประสิทธิภาพบน Test Set (Stratified 80/20 Split)
  
        *Baseline 1 (Dummy Mean): Main (RMSE) = 49.6160 | Support (R^2) = -0.002025
        *Baseline 2 (Dummy Median): Main (RMSE) = 51.6703 | Support (R^2) = -0.086725
        *Linear Regression (OLS): Main (RMSE) = 24.0739 | Support (R^2) = 0.7641
        *Decision Tree (max_depth = 3): Main (RMSE) = 27.3371 | Support (R^2) = 0.6958 
          (หากปล่อยให้ max_depth = 16 จะ Overfitting: Train RMSE 0.00 / Test RMSE 39.44)
        *Ridge Regression (Best \alpha = 1.0): Main (RMSE) = 22.7608 | Support (R^2) = 0.7891
          (Champion Model เอาชนะ Baseline ได้มากกว่า 54%)
  ### การเปรียบเทียบ 2-Way vs 3-Way Split: 
        ทั้งสองวิธีเลือกค่า alpha = 1.0 และให้ Test RMSE = 22.7608 (R^2 = 0.7891) เท่ากัน 
        แต่ 3-Way Split มีความน่าเชื่อถือกว่าเพราะแยกชุด Validation ออกมาปรับพารามิเตอร์โดยเฉพาะ
  ### การประเมินความเสถียรด้วย Cross-Validation (K=5 vs K=10):
        K = 5 Fold: RMSE Mean ± SD = 32.6879 ± 6.9008 | R^2 Mean ± SD = 0.6218 ± 0.2230 
        (รันใช้เวลา 0.1468 วินาที — มีความเสถียรสูงกว่า ค่า SD แคบกว่า) 
        K = 10 Fold: RMSE Mean ± SD = 30.9818 ± 9.4970 | R^2 Mean ± SD = 0.5849 ± 0.3341 
        (ผันผวนสูงกว่า เกิด Fold ที่ค่า R^2 ติดลบเมื่อสัปดาห์ระบาดกระจุกตัว)

# **10\. สรุปผลการวิเคราะห์/ข้อเสนอแนะสรุปผล**
  ### โมเดล Ridge Regression (alpha = 1.0) เหมาะสมที่สุดสำหรับนำไปใช้งานจริง
      เนื่องจากรับมือกับชุดข้อมูลขนาด 208 แถวได้ดี ไม่เกิด Overfitting เหมือน Decision Tree   
      และช่วยลดความคลาดเคลื่อนลงได้เกินครึ่งหนึ่งจาก Baseline
  ### ข้อเสนอแนะด้าน Data Pipeline: 
      ควรรักษาการใช้ Pipeline ร่วมกับคำสั่ง .shift(1)   
      ในการสร้าง Feature อนุกรมเวลา เพื่อป้องกัน Data Leakage ครบทุกมิติในการประมวลผลข้อมูลจริง
  ### ข้อเสนอแนะการพัฒนาต่อยอด:
      ควรทดลองพัฒนาสถาปัตยกรรมทำนายอนาคตแบบหลายช่วงเวลา (Multi-step Direct Forecasting)  
      และดึงปัจจัยภายนอกเพิ่มเติมเข้ามาเสริมเพื่อรองรับการวางแผนเตียงระยะยาวของโรงพยาบาล
