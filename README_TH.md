[English](README.md) | **ภาษาไทย**

# Week 01 — LLM Inference Foundation Demo

โปรเจกต์เริ่มต้นสำหรับศึกษาว่า chat model รับข้อความ แบ่งข้อความเป็น token และสร้างคำตอบด้วย generation parameters อย่างไร โดยทดลองจริงบน Google Colab และวิเคราะห์ output ตามหลักฐานแทนการคาดเดา

## สิ่งที่สาธิตได้

- โหลด `Qwen/Qwen2.5-0.5B-Instruct` และ tokenizer บน Google Colab
- ตรวจ token IDs และจำนวน token ของข้อความไทยและอังกฤษ
- ใช้ chat template กับข้อความแบบ `system` และ `user`
- เปรียบเทียบ `temperature`, `top_p` และ `max_new_tokens` แบบเปลี่ยนตัวแปรครั้งละหนึ่งค่า
- ออกแบบการทดลองเปรียบเทียบ prompt กำกวมกับ prompt ที่ระบุบริบท LLM
- แยกความตรงบริบทออกจากความถูกต้องตามข้อเท็จจริง
- อธิบายความแตกต่างระหว่าง inference กับ training

## สภาพแวดล้อมที่บันทึกจากการรัน

| รายการ | ค่า |
|---|---|
| Platform | Google Colab |
| GPU | Tesla T4 |
| Model | `Qwen/Qwen2.5-0.5B-Instruct` |
| PyTorch | `2.11.0+cu128` |
| Transformers | `5.15.0` |
| Seed | `42` |

เวอร์ชันข้างต้นเป็นค่าที่ปรากฏใน output ตอนทดลอง ไม่ใช่ข้อกำหนดว่าต้องใช้เวอร์ชันเดียวกันทุกประการ

## การทดลองหลัก

การทดลอง A–E ใช้ prompt และ seed เดียวกัน แล้วเปลี่ยน generation parameter หลักครั้งละหนึ่งค่า

| Experiment | Temperature | Top-p | Max new tokens | สิ่งที่พบจาก run นี้ |
|---|---:|---:|---:|---|
| A — Baseline | 0.7 | 0.9 | 120 | คำตอบกว้างและถูกตัดกลางประโยค |
| B — Low temperature | 0.2 | 0.9 | 120 | อ่านต่อเนื่องกว่า C แต่เลือกความหมาย blockchain |
| C — High temperature | 1.2 | 0.9 | 120 | เลือก blockchain เช่นเดียวกับ B แต่ข้อความสับสนและมีคำผิดมากกว่า |
| D — Low top-p | 0.7 | 0.4 | 120 | รูปแบบเปลี่ยนเป็นรายการ แต่ run เดียวไม่พอพิสูจน์สาเหตุทั่วไป |
| E — Short output | 0.7 | 0.9 | 40 | เป็นช่วงต้นเดียวกับ A และถูกตัดเร็วกว่า |

รายละเอียดและ output เต็มอยู่ใน [experiment_summary.md](experiment_summary.md) และ [sample_outputs.json](sample_outputs.json)

## การทดลองอิสระ

คำถาม: การเพิ่มคำว่า “ในบริบทของ LLM และ tokenizer” ช่วยให้คำตอบเรื่อง token ตรงหัวข้อมากขึ้นหรือไม่?

ผลจาก run นี้สนับสนุนสมมติฐานเพียงบางส่วน คำตอบที่ระบุบริบทกล่าวถึง NLP, language model training และการทำนาย จึงใกล้หัวข้อ LLM มากกว่า prompt กำกวม แต่ทั้งสองคำตอบยังไม่ถูกต้องและไม่สมบูรณ์

ข้อสรุปสำคัญ:

> การเพิ่มบริบทช่วยให้คำตอบตรงหัวข้อมากขึ้น แต่ไม่ได้รับประกันความถูกต้องตามข้อเท็จจริง

## วิธีเปิดดู

1. เปิด [week_01_llm_basics.ipynb](week_01_llm_basics.ipynb) ใน Google Colab
2. เลือก GPU runtime หากต้องการรันโมเดลซ้ำ
3. รันเซลล์ตามลำดับจากบนลงล่าง
4. เปรียบเทียบ output ที่ได้กับผลตัวอย่าง โดยคำนึงว่ารุ่น package, hardware และการสุ่มอาจทำให้ผลต่างกัน

## ข้อจำกัด

- ใช้โมเดลขนาด 0.5B เพียงโมเดลเดียว
- การเปรียบเทียบแต่ละ configuration มีเพียงหนึ่ง run
- prompt คำว่า `token` ในการทดลอง A–E กำกวม จึงเป็นตัวแปรแทรก
- output หลายรายการถูกตัดก่อนจบ
- ความตรงบริบทไม่ได้พิสูจน์ความถูกต้อง
- ยังไม่มี evaluation dataset หรือ human-scoring rubric

## ทักษะที่แสดงในชิ้นงาน

`Google Colab` · `Python` · `Hugging Face Transformers` · `Tokenization` · `Chat Template` · `LLM Inference` · `Controlled Experiments` · `Evidence-based Analysis`
