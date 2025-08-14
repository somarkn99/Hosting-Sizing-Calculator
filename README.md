# 📖 Hosting Sizing Calculator – User Guide

📌 **Google Sheet Link:** [Open the Calculator](https://docs.google.com/spreadsheets/d/1cw3d0st85j5x7Qzaq8vFxGy8P2UPkAW7VCdQYyvEciU/edit?usp=sharing)

## 1️⃣ Entering Data (Inputs)
Fill in the blue column (C) with your project details:

1. **Project Type**  
   Select your project type from the dropdown:  
   `Laravel`, `WooCommerce`, `Node`, `Django`, `Flask`, `WordPress`, `Other`

2. **Concurrent Users**  
   Peak number of users connected at the same time.

3. **Avg Page Size (KB)**  
   Average page size in kilobytes (HTML + images + CSS + JS).

4. **Monthly Visitors**  
   Estimated monthly unique visitors.

5. **Redis / Object Cache**  
   - `Yes` if you are using Redis or any Object Caching.  
   - `No` if not.

6. **Headroom (%)**  
   Safety margin above your calculated needs to handle spikes. Recommended: **30%**.

7. **Separate DB Server**  
   - `Yes` if your database runs on a separate server.  
   - `No` if it’s on the same server.

8. **Avg Pages per Visit**  
   Average number of pages viewed per visitor session.

9. **CDN Offload (%)**  
   Expected percentage of bandwidth reduction via CDN (e.g., 40%).

---

## 2️⃣ Understanding the Factors
- **Base RAM/100** & **Base CPU/100**: Resource usage per 100 concurrent users, based on project type.  
- **Cache Factor**: Reduces resource needs when caching is enabled.  
- **Headroom Factor**: Adds the safety margin.  
- **DB Factor**: Lowers RAM requirement if the DB is on a separate server.  
- **CDN Factor**: Lowers bandwidth usage if CDN is in place.

---

## 3️⃣ Reading the Results (Outputs)
The right column (F) shows the calculated results automatically:

- **Recommended RAM (GB)**: Suggested amount of memory.  
- **Recommended CPU Cores**: Suggested number of CPU cores.  
- **Estimated Monthly Bandwidth (GB)**: Expected monthly bandwidth usage.

---

## 4️⃣ Notes
- These values are estimates for initial hosting plan selection.
- Always validate with **Load Testing** using tools such as:
  - [`k6`](https://k6.io/)
  - [`Apache JMeter`](https://jmeter.apache.org/)
- Monitor real usage after launch and adjust resources if needed.

---

## 5️⃣ How to Use in Google Sheets
1. Open the provided Google Sheet link.
2. Go to **File → Make a Copy** to save your own editable version.
3. Fill in your inputs (blue cells).
4. Review the calculated outputs and adjust your hosting plan accordingly.

---

## Credits

- [Somar kesen](https://www.linkedin.com/in/somarkesen/)