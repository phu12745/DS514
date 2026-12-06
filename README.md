# DS514

# AI Job Trend
โครงการวิเคราะห์ข้อมูลและการสร้างโมเดล Machine Learning

## 1. บทนำ (Introduction)
ในปัจจุบันปัญญาประดิษฐ์ (AI) กำลังมีบทบาทสำคัญมากขึ้นเรื่อย ๆในสังคมการทำงานและการดำเนินการด้านธุรกิจโดยเฉพาะการนำ AI มาประยุกต์ใช้ในการปฏิบัติงาน ซึ่งสามารถที่จะช่วยในการลดระยะเวลาในการทำงาน เพิ่มประสิทธิภาพในการทำงานและช่วยลดต้นทุนด้านแรงงานในองค์กรได้ ดังนั้นองค์กรจึงจำเป็นต้องมีข้อมูลและเครื่องมือช่วยวิเคราะห์เพื่อประเมินความเป็นไปได้ในการนำ AI มาใช้ทดแทนแรงงานในแต่ละตำแหน่งงานอย่างเหมาะสม

## 2. วัตถุประสงค์ (Objectives)
ในมุมมองของผู้บริหารต้องการทำนายความสามารถในการนำ AI มาแทนที่แรงงานในบางตำแหน่ง ซึ่งจะทำนายจากค่าเปอร์เซ็นต์ความเสี่ยงของ AI ในการแทนที่งาน (AI Automation Risk (%)) โดยพิจารณาจาก AI Exposure (%), Remote Work Ratio (%), Median Salary, Experience Required (Years), Job Growth Rate (%), Industry, Education Level, Gender Diversity (%), Location เพื่อนำ AI มาใช้แทนที่แรงงานในบางตำแหน่งและลดต้นทุนด้านแรงงานขององค์กรในระยะยาว

## 3. คำถามและสมมติฐาน (Questions & Hypothesis)
**คำถาม (Questions)**
- AI Exposure (%), Remote Work Ratio (%), Median Salary, Experience Required (Years), Job Growth Rate (%), Industry, Education Level, Gender Diversity (%), Location มีความสัมพันธ์อย่างไรต่อค่า AI Automation Risk (%)

**สมมติฐาน (Hypothesis)**
AI Exposure (%), Remote Work Ratio (%), Median Salary, Experience Required (Years), Job Growth Rate (%), Industry, Education Level, Gender Diversity (%), Location เป็นปัจจัยที่ส่งผลต่อค่า AI Automation Risk (%)

## 4. แหล่งที่มาของข้อมูล (Data Source)
**Dataset 1**
- Dataset Name: AI Impact on Job Market: (2024–2030)
- Source: Kaggle
- Dataset สำหรับวิเคราะห์ข้อมูล AI Automation Risk (%)
- Link: [here](https://www.kaggle.com/datasets/sahilislam007/ai-impact-on-job-market-20242030/data)
    
**Dataset 2**
- Dataset Name: The Anthropic Economic Index
- Source: Hugging Face
- Dataset สำหรับจัดเตรียมข้อมูล AI Exposure (%)
- Link: [here](https://huggingface.co/datasets/Anthropic/EconomicIndex)
    
## 5. รายละเอียดข้อมูล (Dataset Description)
**ตัวแปรเป้าหมาย (Target Variable)**
- AI Automation Risk (%)

**ตัวแปรอิสระ (Features)**
Numerical Variables
- AI Exposure (%)
- Remote Work Ratio (%)
- Median Salary
- Experience Required
- Job Growth Rate (%) 
- Education Level
- Gender Diversity (%)

Categorical Variable
- Industry
- Location

## 6. การวิเคราะห์ข้อมูลเชิงสำรวจ (Exploratory Data Analysis: EDA)
- ตรวจสอบการกระจายของข้อมูลแต่ละตัวแปร
- วิเคราะห์ความสัมพันธ์ระหว่างตัวแปรด้วย Correlation Heatmap
- เปรียบเทียบ Boxplot ของ Automation Risk (%) แต่ละ Industry
- เปรียบเทียบ Boxplot ของ Automation Risk (%) แต่ละ Location

## 7. การพัฒนาโมเดล (Model Development)
### 7.1 การเตรียมข้อมูล
- แยกข้อมูลเป็น Features และ Target
- แปลงข้อมูลเชิงกลุ่มให้อยู่ในรูปแบบเชิงตัวเลข    
- แบ่งข้อมูลเป็น Training Set และ Test Set
    
### 7.2 โมเดลที่ใช้ในการศึกษา
**Linear Regression**
- เป็นโมเดลพื้นฐานสำหรับทำนายผลลัพธ์ที่เป็นตัวเลข โดยใช้ความสัมพันธ์ระหว่างตัวแปรอิสระและตัวแปรตาม
- ใช้สำหรับวิเคราะห์ว่าปัจจัยตัวแปรอิสระต่างๆ ส่งผลต่อ AI Automation Risk (%) อย่างไร

**Decision Tree**
- เป็นโมเดลที่สามารถเรียนรู้ความสัมพันธ์ที่ซับซ้อนและไม่จำเป็นต้องเป็นความสัมพันธ์เชิงเส้นระหว่างตัวแปรได้
- สามารถใช้ทำนายค่า AI Automation Risk (%) โดยพิจารณาจากปัจจัยตัวแปรอิสระต่างๆ

### 7.3 การประเมินประสิทธิภาพของโมเดล
ตัวชี้วัดที่ใช้:
- MAE       
- RMSE   
- R²    

## 8. ผลการทดลอง (Results)
| Model | MAE | RMSE | R² |
|:---|---:|---:|---:|---:|
| Linear Regression | ค่า MAE | ค่า RMSE | ค่า R² |
| Decision Tree | ค่า MAE | ค่า RMSE | ค่า R² |

**สรุปผล:**


## 9. บทสรุป (Conclusion)
