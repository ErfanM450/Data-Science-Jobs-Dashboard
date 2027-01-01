# داشبورد آگهی‌های شغلی حوزه داده در Power BI

پروژه‌ای مبتنی بر Power BI با هدف بررسی بازار کار مشاغل حوزه داده، شرایط استخدام، الزامات شغلی و روندهای حقوق و دستمزد، با استفاده از داده‌های واقعی آگهی‌های استخدامی.

---

## ۱. مقدمه (Introduction)

این داشبورد برای **جویندگان کار، افرادی که قصد تغییر مسیر شغلی دارند و متخصصانی که به دنبال فرصت‌های شغلی در صنعت داده هستند** طراحی شده است تا یکی از مشکلات رایج آن‌ها را برطرف کند: پراکندگی اطلاعات مربوط به بازار کار حوزه داده و دشواری در درک و تحلیل این اطلاعات.

این پروژه با استفاده از مجموعه‌داده‌ای واقعی شامل آگهی‌های شغلی حوزه داده در سال ۲۰۲۴، از جمله عناوین شغلی، حقوق و موقعیت‌های جغرافیایی، بستری یکپارچه و کاربرپسند فراهم می‌کند تا کاربران بتوانند روندهای بازار کار، شرایط استخدام، الزامات شغلی و وضعیت حقوق و دستمزد را بررسی کنند.

هدف این داشبورد کمک به کاربران برای درک بهتر بازار کار حوزه داده و اتخاذ تصمیم‌های آگاهانه‌تر درباره مسیر شغلی خود است.

## ۲. مجموعه‌داده (Dataset)

این پروژه از مجموعه‌داده‌ای شامل آگهی‌های شغلی مرتبط با حوزه داده در سال ۲۰۲۴ استفاده می‌کند.

- **منبع داده (Data Source):** [Luke Barrousse github](https://drive.google.com/drive/folders/1DWmAUNAuamqinMvpQiko_bZzXKG7JEr5)
- **بازه زمانی (Time Period):** سال ۲۰۲۴
- **تعداد رکوردها (Number of Records):** 478895
- **فیلدهای اصلی داده (Key Data Fields):** 

| Column Name | Persian Description |
|---|---|
| Job Title | عنوان شغلی |
| Job Location | موقعیت جغرافیایی شغل |
| Job Via | پلتفرم انتشار آگهی شغلی |
| Schedule Type | نوع همکاری |
| Work From Home | امکان دورکاری |
| Job Posted Date | تاریخ انتشار آگهی شغلی |
| Degree Needed | مدرک تحصیلی موردنیاز |
| Health Insurance | بیمه درمانی |
| Yearly Salary | میانگین حقوق سالانه (میانگین بازه حقوق) |
| Hourly Salary | میانگین حقوق ساعتی (میانگین بازه حقوق) |
| Company Name | نام شرکت |
| Job Skills | مهارت‌های موردنیاز شغل |
| Is Senior | ارشد بودن موقعیت شغلی |

این مجموعه‌داده شامل اطلاعاتی مانند عناوین شغلی، تخمین حقوق و دستمزد، موقعیت‌های جغرافیایی و ویژگی‌های مرتبط با شرایط استخدام است.

## ۳. ابزارها و مهارت‌های به‌کاررفته (Tools & Skills Showcased)

این پروژه فرصتی برای آشنایی با قابلیت‌های کلیدی Power BI و به‌کارگیری تکنیک‌های تحلیل داده فراهم کرد.

- **⚙️ تبدیل و آماده‌سازی داده‌ها (ETL) با Power Query:** پاک‌سازی، ساختاربندی و آماده‌سازی داده‌های خام برای تحلیل، از طریق مدیریت مقادیر گمشده، تغییر نوع داده‌ها و ایجاد ستون‌های جدید.
- **🧮 محاسبات و معیارها با DAX (DAX & Measures):** استفاده از محاسبات و Measureها برای استخراج بینش‌های کلیدی و محاسبه شاخص‌های عملکردی (KPI)، مانند میانه حقوق سالانه (Median Yearly Salary) و تعداد آگهی‌های شغلی (Job Count).
- **📊 مصورسازی داده‌ها (Data Visualization):** استفاده از انواع نمودارها، از جمله نمودارهای ستونی، میله‌ای، دایره‌ای، پراکندگی و درختی (Column, Bar, Pie, Scatter & Treemap) برای مقایسه ویژگی‌های مشاغل و شناسایی الگوها.
- **🗺️ تحلیل جغرافیایی (Geospatial Analysis):** استفاده از نمودارهای نقشه‌ای (Map Charts) برای نمایش پراکندگی جغرافیایی فرصت‌های شغلی.
- **🔢 شاخص‌های کلیدی و جداول (KPI Indicators & Tables):** استفاده از کارت‌ها (Cards) برای نمایش شاخص‌های کلیدی و جداول (Tables) برای ارائه اطلاعات جزئی‌تر با قابلیت مرتب‌سازی.
- **🎨 طراحی داشبورد (Dashboard Design):** طراحی چیدمانی کاربردی و از نظر بصری جذاب، با استفاده از انواع نمودارها برای انتقال مؤثرتر اطلاعات و یافته‌های حاصل از تحلیل داده‌ها.
- **🖱️ گزارش‌سازی تعاملی (Interactive Reporting):**
  - **Slicers:** برای فیلتر کردن پویای گزارش بر اساس عنوان شغلی و سایر فیلدهای مرتبط.
  - **Buttons & Bookmarks:** برای ایجاد تجربه‌ای روان و یکپارچه در پیمایش میان صفحات.
  - **Drill-Through:** برای انتقال از نمای کلی و خلاصه به نماهای جزئی‌تر و بررسی اطلاعات مربوط به عناوین شغلی یا کشورهای مشخص.

[تکمیل شود: ابزارها، نمودارها یا قابلیت‌هایی را که در پروژه استفاده نکرده‌اید، حذف کنید.]

## ۴. نمای کلی داشبورد (Dashboard Preview)

این داشبورد در هفت صفحه طراحی شده است که هرکدام بر جنبه متفاوتی از بازار کار حوزه داده تمرکز دارند. این صفحات در کنار یکدیگر، تجربه‌ای تعاملی فراهم می‌کنند که به کاربران امکان می‌دهد روندهای بازار کار را بررسی کنند، مشاغل مختلف را با یکدیگر مقایسه کنند و اطلاعات مربوط به کشورها و عناوین شغلی مشخص را با جزئیات بیشتری مورد بررسی قرار دهند.

### صفحه اول: نمای کلی (Overview)

![Page1-Overview.png](/Images/Page1-Overview.png)

این صفحه نمایی کلی از بازار کار حوزه داده ارائه می‌دهد و شاخص‌های کلیدی مانند تعداد کل آگهی‌های شغلی، میانه حقوق و دستمزد و توزیع آگهی‌های شغلی بر اساس عناوین مختلف شغلی را نمایش می‌دهد. این اطلاعات به کاربران کمک می‌کند تا در یک نگاه، درک سریعی از وضعیت کلی بازار کار به دست آورند.

همچنین این صفحه از قابلیت Drill-Through پشتیبانی می‌کند و به کاربران اجازه می‌دهد برای مشاهده اطلاعات جزئی‌تر درباره کشورهای مشخص و عناوین شغلی خاص، به صفحات پنجم و ششم منتقل شوند.

### صفحه دوم: مشاغل پرتقاضا (Popular Jobs)

![Page2-Popular_Jobs.png](/Images/Page2-Popular_Jobs.png)

این صفحه محبوب‌ترین موقعیت‌های شغلی در صنعت داده را بر اساس تعداد آگهی‌های استخدامی نمایش می‌دهد. همچنین موقعیت‌های شغلی Senior و غیر Senior را از نظر حقوق و دستمزد، میزان تحصیلات موردنیاز و تعداد آگهی‌های شغلی با یکدیگر مقایسه می‌کند.

این تحلیل بر سه نقش اصلی در صنعت داده تمرکز دارد:

- **تحلیلگر داده (Data Analyst)**
- **مهندس داده (Data Engineer)**
- **دانشمند داده (Data Scientist)**

با مقایسه این نقش‌ها با موقعیت‌های شغلی Senior متناظر آن‌ها، کاربران می‌توانند تفاوت‌ها را از نظر تقاضای بازار کار، حقوق و دستمزد و الزامات تحصیلی در سطوح مختلف تجربه بررسی کنند.

### صفحه سوم: شرایط شغلی (Job Conditions)

![Page3-Job_Conditions](/Images/Page3-Job_Conditions.png)

این صفحه ویژگی‌ها و شرایط مختلف مرتبط با مشاغل حوزه داده را بررسی می‌کند.

مصورسازی‌های این صفحه شامل موارد زیر هستند:

- **دورکاری (Work from Home):** توزیع فرصت‌های شغلی دارای امکان دورکاری و فرصت‌هایی که نیازمند حضور در محل کار هستند را نمایش می‌دهد.
- **الزامات تحصیلی (Education Requirements):** مدارک و مقاطع تحصیلی موردنیاز برای موقعیت‌های شغلی مختلف را نمایش می‌دهد.
- **حقوق ساعتی در مقایسه با حقوق سالانه (Hourly vs. Yearly Salary):** یک نمودار حبابی (Bubble Chart) که حقوق ساعتی و سالانه را در عناوین شغلی مختلف با یکدیگر مقایسه می‌کند. اندازه حباب‌ها نشان‌دهنده تعداد آگهی‌های شغلی است. این نمودار به کاربران کمک می‌کند تا مشاغل با حقوق بالاتر را شناسایی کنند و هم‌زمان تعداد فرصت‌های شغلی موجود برای آن‌ها را نیز در نظر بگیرند.

  برای مثال، مهندسان یادگیری ماشین (Machine Learning Engineers) از بالاترین میزان حقوق ساعتی و سالانه برخوردارند؛ با این حال، تعداد آگهی‌های شغلی مربوط به این موقعیت در مقایسه با بسیاری از مشاغل دیگر نسبتاً پایین است.

- **انواع قراردادهای شغلی (Job Types):** یک نمودار درختی (Treemap) که توزیع انواع قراردادهای کاری، از جمله تمام‌وقت (Full-time)، پاره‌وقت (Part-time) و قراردادی (Contract) را نمایش می‌دهد.

### صفحه چهارم: روندهای بازار کار (Job Trends)

![Page4-Job_Trends](/Images/Page4-Job_Trends.png)

این صفحه تغییرات روند انتشار آگهی‌های شغلی را در طول سال بررسی می‌کند.

در این صفحه از نمودار مساحتی (Area Chart) برای مقایسه روند آگهی‌های شغلی در موقعیت‌های Senior و غیر Senior استفاده شده است. این نمودار به کاربران امکان می‌دهد تغییرات تقاضا برای سطوح مختلف تجربه کاری را در طول زمان مشاهده کنند.

همچنین کاربران می‌توانند تغییرات سهم آگهی‌های شغلی مربوط به نقش‌های مختلف را در طول سال بررسی کنند و درک بهتری از تغییرات تقاضا برای مشاغل گوناگون در صنعت داده به دست آورند.

### صفحه پنجم: جزئیات کشور (Country Details – Drill-Through)

![Page5-Specific_Country](/Images/Page5-Specific_Country.png)

این صفحه به کاربران امکان می‌دهد بازار کار یک کشور مشخص را با جزئیات بیشتری بررسی کرده و تعداد و ویژگی‌های فرصت‌های شغلی موجود در آن کشور را مشاهده کنند.

این صفحه شامل Slicerهای تعاملی است که به کاربران اجازه می‌دهند داده‌ها را بر اساس ترجیحات خود فیلتر کرده و تحلیل‌های دقیق‌تری انجام دهند.

برای مثال:

- فردی که به دنبال موقعیت شغلی **مهندس ارشد داده (Senior Data Engineer) با امکان دورکاری در کانادا** است، می‌تواند فیلترهای مرتبط را اعمال کرده و فرصت‌های شغلی متناسب با شرایط خود را بررسی کند.
- فردی که به دنبال موقعیت‌های شغلی **تحلیلگر داده (Data Analyst) و دانشمند داده (Data Scientist) در آمریکا** است، اما مدرک دانشگاهی ندارد، می‌تواند نتایج را فیلتر کند تا فرصت‌های شغلی مرتبط با شرایط خود را شناسایی کند.

این صفحه همچنین شامل نموداری برای نمایش روند انتشار آگهی‌های شغلی در طول سال است. این قابلیت به کاربران کمک می‌کند دوره‌هایی را که تعداد فرصت‌های شغلی بیشتری در دسترس بوده است شناسایی کنند. چنین اطلاعاتی می‌تواند هنگام تصمیم‌گیری درباره زمان مناسب برای تمرکز بر جست‌وجوی شغل مفید باشد.

علاوه بر این، یک دکمه **Clear All Slicers** در نظر گرفته شده است که به کاربران اجازه می‌دهد تمام فیلترهای اعمال‌شده را به‌سرعت پاک کرده و به نمای پیش‌فرض بازگردند.

### صفحه ششم: جزئیات عنوان شغلی (Job Title Details – Drill-Through)

![Page6-Specific_Job](/Images/Page6-Job_Title_Details.png)

این صفحه برای کاربرانی طراحی شده است که عنوان شغلی مشخصی را در نظر دارند و می‌خواهند فرصت‌های شغلی مرتبط با آن را در کشورهای مختلف بررسی کنند.

در این صفحه مجموعه‌ای از مصورسازی‌های استفاده‌شده در بخش‌های دیگر داشبورد، با تمرکز بر عنوان شغلی انتخاب‌شده، در کنار یکدیگر قرار گرفته‌اند.

این صفحه سه شاخص کلیدی را از طریق کارت‌های KPI نمایش می‌دهد:

- **تعداد آگهی‌های شغلی (Job Count):** تعداد کل آگهی‌های استخدامی مربوط به عنوان شغلی انتخاب‌شده.
- **میانه حقوق سالانه (Median Yearly Salary):** میانه حقوق سالانه برای موقعیت شغلی انتخاب‌شده.
- **میانه حقوق ساعتی (Median Hourly Salary):** میانه حقوق ساعتی برای موقعیت شغلی انتخاب‌شده.

سایر مصورسازی‌های این صفحه اطلاعات زیر را در اختیار کاربران قرار می‌دهند:

- **روند انتشار آگهی‌های شغلی (Job Posting Trends):** تغییرات تعداد فرصت‌های شغلی در طول سال.
- **پلتفرم‌های برتر انتشار آگهی (Top Hiring Platforms):** پلتفرم‌هایی که بیشترین تعداد آگهی شغلی را برای موقعیت انتخاب‌شده منتشر کرده‌اند.
- **انواع قراردادهای شغلی (Job Types):** یک نمودار درختی (Treemap) برای نمایش توزیع انواع قراردادهای کاری.
- **پراکندگی جغرافیایی (Geographical Distribution):** تعداد فرصت‌های شغلی موجود در کشورهای مختلف.

این مصورسازی‌ها در کنار یکدیگر به کاربران کمک می‌کنند تا متوجه شوند فرصت‌های شغلی موردنظرشان در کدام کشورها متمرکز شده‌اند، حقوق و دستمزد در چه شرایطی تفاوت دارد و کدام پلتفرم‌ها بیشترین تعداد آگهی‌های مرتبط با موقعیت شغلی موردنظر آن‌ها را ارائه می‌دهند.

### صفحه هفتم: روند تغییرات حقوق و دستمزد (Salary Trends)

![page7-Salary_trend](/Images/Page7-Salary_Trend.png)

این صفحه شامل یک نمودار ماتریسی تعاملی (Matrix) است که به کاربران امکان می‌دهد روند تغییرات حقوق و دستمزد را در عناوین شغلی مختلف با جزئیات بیشتری بررسی کنند.

کاربران می‌توانند با استفاده از قابلیت Drill-Down در ماتریس، تغییرات حقوق را در نقش‌های شغلی مختلف مشاهده کرده و روندهای مربوط به حقوق و دستمزد را در سطوح جزئی‌تر با یکدیگر مقایسه کنند.

این قابلیت تصویر شفاف‌تری از الگوهای حقوق و دستمزد در بازار کار حوزه داده در اختیار کاربران قرار می‌دهد.



# Data Science Job Postings Dashboard in Power BI 

A Power BI project exploring the data job market, employment conditions, job requirements, and salary trends using real-world job posting data.

---

## 1. Introduction

This dashboard was created for **Job Seekers, Career Changers, and professionals exploring opportunities in the data industry** to address a common problem: information about the data job market is scattered and difficult to understand.

Using a real-world dataset of 2024 data job postings, including job titles, salaries, and locations, this project provides a single, easy-to-use interface to explore market trends, employment conditions, job requirements, and compensation.

The goal is to help users better understand the data job market and make more informed career decisions.

## 2. Dataset

This project uses a dataset containing data-related job postings from 2024.

- **Data Source:** [Luke Barrousse github](https://drive.google.com/drive/folders/1DWmAUNAuamqinMvpQiko_bZzXKG7JEr5)]
- **Time Period:** 2024
- **Number of Records:** 478895
- **Key Data Fields:** 
- `Job Title`
- `Job Location`
- `Job Via`
- `Schedule Type`
- `Work From Home`
- `Job Posted Date`
- `Degree Needed`
- `Health Insurance`
- `Yearly Salary`
- `Hourly Salary`
- `Company Name`
- `Job Skills`
- `Is Senior`

The dataset includes information such as job titles, salary estimates, locations, and employment characteristics.

## 3. Tools & Skills Showcased

This project provided an opportunity to explore and apply key Power BI features and data analysis techniques.

- **⚙️ Data Transformation (ETL) with Power Query:** Cleaned, shaped, and prepared raw data for analysis by handling missing values, changing data types, and creating new columns.
- **🧮 DAX & Measures:** Used calculations and measures to derive key insights and KPIs such as Median Yearly Salary and Job Count.
- **📊 Data Visualization:** Utilized different chart types, including Column, Bar, Pie, Scatter, and Treemap charts, to compare job characteristics and identify patterns.
- **🗺️ Geospatial Analysis:** Leveraged Map Charts to visualize the geographical distribution of job opportunities.
- **🔢 KPI Indicators & Tables:** Used Cards to display key metrics and Tables to provide detailed, sortable information.
- **🎨 Dashboard Design:** Designed an intuitive and visually appealing layout, exploring different chart types to communicate insights effectively.
- **🖱️ Interactive Reporting:**
  - **Slicers:** To dynamically filter the report by Job Title and other relevant fields.
  - **Buttons & Bookmarks:** To create a seamless navigation experience.
  - **Drill-Through:** To navigate from high-level summaries to detailed views of specific job titles.

[TO COMPLETE: Remove any tools, charts, or features that you did not actually use.]

## 4. Dashboard Preview
The dashboard is organized into six pages, each focusing on a different aspect of the data job market. Together, these pages provide an interactive experience, allowing users to explore market trends, compare job roles, and investigate specific countries and job titles.

### Page 1: Overview

![Page1-Overview.png](/Images/Page1-Overview.png)

This page provides a high-level overview of the data job market, showcasing key metrics such as total job postings, median salaries, and the distribution of job postings across different job titles. It helps users quickly understand the overall market landscape.

The page also features Drill-Through functionality, allowing users to explore more detailed information about specific countries and job titles on Pages 5 and 6.

### Page 2: Popular Jobs

![Page2-Popular_Jobs.png](/Images/Page2-Popular_Jobs.png)

This page highlights the most popular job positions in the data industry based on the number of job postings. It also compares senior and non-senior positions in terms of salary, required education, and job posting volume.

The analysis focuses on three major roles in the data industry:

- **Data Analyst**
- **Data Engineer**
- **Data Scientist**

By comparing these roles with their senior-level counterparts, users can explore differences in job demand, compensation, and educational requirements across different experience levels.

### Page 3: Job Conditions

![Page3-Job_Conditions](/Images/Page3-Job_Conditions.png)

This page explores different characteristics and employment conditions associated with data-related jobs.

It includes the following visualizations:

- **Work from Home:** Shows the distribution of remote and non-remote job opportunities.
- **Education Requirements:** Displays the educational qualifications required for different job positions.
- **Hourly vs. Yearly Salary:** A bubble chart comparing hourly and yearly salaries across different job titles, with bubble size representing the number of job postings. This allows users to identify high-paying roles while also considering the availability of job opportunities.

  For example, Machine Learning Engineers have some of the highest hourly and yearly salaries, but their number of job postings is relatively low compared to other roles.

- **Job Types:** A Treemap showing the distribution of employment types, including Full-time, Part-time, and Contract positions.

### Page 4: Job Trends

![Page4-Job_Trends](/Images/Page4-Job_Trends.png)

This page explores how job posting trends change throughout the year.

It uses an Area Chart to compare the trends in senior and non-senior job postings, allowing users to observe how demand for different experience levels changes over time.

Users can also examine how the proportion of job postings for different roles changes throughout the year, providing a better understanding of shifts in demand across the data industry.

### Page 5: Country Details (Drill-Through)

![Page5-Specific_Country](/Images/Page5-Specific_Country.png)

This page allows users to dive deeper into the job market of a specific country and explore the number and characteristics of available job opportunities.

It includes interactive slicers that allow users to filter the data and perform more granular analyses based on their preferences.

For example:

- Someone looking for **remote Senior Data Engineer** positions in Canada can apply the relevant filters to explore matching opportunities.
- Someone interested in **Data Analyst and Data Scientist** positions in the USA, but without a university degree, can filter the results to identify relevant opportunities.

The page also includes a job posting trend visualization, helping users identify periods throughout the year when more job opportunities were available. This can provide useful insights when deciding when to focus their job search.

Additionally, a **Clear All Slicers** button allows users to quickly reset all applied filters and return to the default view.

### Page 6: Job Title Details (Drill-Through)

![Page6-Specific_Job](/Images/Page6-Job_Title_Details.png)

This page is designed for users who already have a specific job title in mind and want to explore the availability of that role across different countries.

It brings together several visualizations used throughout the dashboard, but focuses specifically on the selected job title.

The page highlights three key metrics through KPI Cards:

- **Job Count:** Total number of job postings for the selected job title.
- **Median Yearly Salary:** The median annual salary for that position.
- **Median Hourly Salary:** The median hourly salary for that position.

Additional visualizations provide insights into:

- **Job Posting Trends:** How the number of job opportunities changes throughout the year.
- **Top Hiring Platforms:** Which platforms have the highest number of job postings for the selected role.
- **Job Types:** A Treemap showing the distribution of employment types.
- **Geographical Distribution:** The number of available opportunities across different countries.

Together, these visualizations help users understand where specific job opportunities are concentrated, how compensation varies, and which platforms offer the most listings for their preferred role.

### Page 7: Salary Trends

![page7-Salary_trend](/Images/Page7-Salary_Trend.png)

This page features an interactive Matrix visual that allows users to explore salary trends across different job titles in greater detail.

By drilling down into the matrix, users can examine how salaries vary across different job roles and compare compensation trends at a more granular level. This provides a clearer picture of salary patterns across the data job market.