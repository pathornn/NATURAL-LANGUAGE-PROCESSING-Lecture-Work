แบบฝึกหัด Chapter 1

ส่วน A: ทฤษฎี

ทำไม preprocessing จึงสำคัญต่อขั้นตอนถัดไปใน pipeline ให้ยกตัวอย่างปัญหาที่จะเกิดถ้าไม่ทำ lowercasing หรือ normalization มา 1 กรณี
ทำไม tokenization ภาษาไทยจึงยากกว่าภาษาอังกฤษ ให้ยกตัวอย่างประโยคที่ตัดคำได้มากกว่า 1 แบบ (เช่น "ตากลม")
ถ้าจะทำระบบ วิเคราะห์รีวิวร้านอาหารว่าบวกหรือลบ คุณจะเลือกทำหรือไม่ทำขั้นตอนไหนบ้างจาก 6 ขั้นตอนข้างต้น ให้อธิบายเหตุผลแต่ละขั้น

ส่วน B: ทำด้วยมือ (ไม่ใช้โค้ด)

ให้ทำ preprocessing กับประโยคนี้ทีละขั้น แล้วแสดงผลลัพธ์ของแต่ละขั้น
<p>The runners were RUNNING faster than the studies predicted!!! 😂 http://x.com</p>

ขั้นตอนคือ cleaning → lowercase → tokenize → remove stopwords → (a) stemming (b) lemmatization

ส่วน C: เขียนโค้ด (ใช้ Colab ได้)

English: เขียนฟังก์ชัน preprocess_en(text) ด้วย NLTK ที่ลบ HTML/URL/emoji, ทำ lowercase, tokenize และตัด stopwords จากนั้นสร้างตารางเปรียบเทียบผลของ PorterStemmer กับ WordNetLemmatizer บนคำเหล่านี้
["studies", "running", "better", "wolves", "happily", "was", "caring"]
ให้ลองแบบใส่ pos='v' ใน lemmatizer ด้วย แล้วสังเกตว่าผลต่างกันอย่างไร
Thai: ใช้ PyThaiNLP กับข้อความนี้
ร้านนี้อร่อยมากกกกก 555555 แต่ที่จอดรถหายากไปหน่อยนะคะ ราคาก็ไม่ได้แพงมาก
(a) ตัดคำด้วย engine newmm และ engine อื่นอีกอย่างน้อย 1 ตัว แล้วเปรียบเทียบผล
(b) เขียน normalization สำหรับตัวอักษรซ้ำ (มากกกกก → มาก) และเสียงหัวเราะ (555555 → <laugh>) ด้วย regex
(c) ตัด stopwords แล้วตรวจดูว่ามีคำสำคัญต่อ sentiment ถูกตัดทิ้งไปหรือไม่ (เช่น "ไม่") ถ้ามี ให้แก้ด้วยการทำ custom stopword list

ส่วน D: Mini practical 🛠️

รวมข้อ 5 กับ 6 เป็นฟังก์ชันเดียว preprocess(text, lang="th"|"en", task="sentiment"|"topic") ที่ปรับขั้นตอนตามประเภทงาน แล้วทดสอบกับรีวิวที่คุณหามาเองอย่างน้อย 5 ข้อความ (ผสมไทยและอังกฤษ) โดยแสดงผลก่อนและหลังทำ preprocessing