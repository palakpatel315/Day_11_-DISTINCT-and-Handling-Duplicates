# 📘 21 Days SQL Challenge – Day 11  
### **Topic:** DISTINCT and Handling Duplicates  

---

## 🎯 **Objective**  
The goal for **Day 11** was to understand how to use the `DISTINCT` keyword to eliminate duplicate records and return unique values or combinations from SQL queries.

---

## 🧠 **Key Learnings**  
- Learned how `DISTINCT` works to remove duplicate rows from query results.  
- Understood that `DISTINCT` applies to all columns in the SELECT clause collectively.  
- Practiced finding **unique combinations** of multiple columns.  
- Compared the difference between `DISTINCT` and `GROUP BY`.  
- Learned that `DISTINCT` can be performance-heavy on large datasets and should be used carefully.  
- Explored how `COUNT(DISTINCT column)` helps in counting unique values.  

---

## 🧩 **Daily Challenge**  
**Question:**  
Find all unique combinations of service and event type from the `services_weekly` table where events are not null or none, along with the count of occurrences for each combination. Order by count descending.

**Query Used:**
```sql
SELECT 
    service,
    event,
    COUNT(*) AS Count
FROM services_weekly
WHERE event IS NOT NULL 
  AND event <> 'none'
GROUP BY service, event
ORDER BY Count DESC;

```

## 📸 **SQL Queries**

![Check_SQL Query File](https://github.com/palakpatel315/Day_11_-DISTINCT-and-Handling-Duplicates/tree/main/Day_11_SQL_Queries)

---
Thank you [Indian Data Club](https://www.linkedin.com/company/indian-data-club/posts/?feedView=all) for starting this challenge and [DPDzero](https://www.linkedin.com/company/dpdzero/) the title sponsor of this challenge

---

## 👩‍💻 **About Me**
**Palak Patel**  
*Aspiring Data Analyst | Skilled in SQL, Power BI, Excel*  
📍 Passionate about turning data into insights and solving real-world business problems.  

🔗 [Connect with me on LinkedIn](https://www.linkedin.com/in/palak-patel-0711242a0/)

---
