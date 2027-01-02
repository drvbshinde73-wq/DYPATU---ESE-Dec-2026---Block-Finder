# DYPATU-ESE Dec 2026 - Block Finder

A one-page website where a student of D. Y. Patil Agriculture & Technical University, Talsande, Kolhapur enters their PRN and sees the **classroom, floor and bench number** allotted to them for the End Semester Examination (ESE), December 2026, with the paper and the date and time of examination.

It is a static site (plain HTML and JavaScript, no server). Open `index.html` in a browser, or host it with **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The Block Finder page |
| `assets/seating.js` | Seating data, one entry per exam session: PRN → classroom or computer lab, bench no. (offline only), paper |
| `assets/dyp-atu-logo.png` | University logo |

## Privacy

This repository is public, so `assets/seating.js` holds only PRN and seat details. It has **no student names and no answer-book (suspension) numbers**.

## Adding the next exam day

Add another object to `window.SEATING` in `assets/seating.js`, with the same fields: `date`, `day`, `session`, `time`, `rooms`, `papers` and `seats`. A student with several exams sees one card per exam.

Current data:

- 09/12/2026, Session I, offline (09:30 AM – 11:30 AM): 576 candidates in 17 classrooms (seat no. from the Session I door posters).
- 09/12/2026, Session II, offline (12:00 PM – 02:00 PM): 515 candidates in 17 classrooms (classroom + bench no.).
- 09/12/2026, Session III, online MOOC Course – I (02:30 PM – 04:30 PM, reporting 02:00 PM): 215 candidates in 12 computer labs (computer lab only).
- 10/12/2026, Session I, offline (09:30 AM – 11:30 AM): 461 candidates in 15 classrooms (Sem-III regular and Sem-III / IV backlog).
- 10/12/2026, Session II, offline (12:00 PM – 02:00 PM): 163 candidates in 6 classrooms (Sem-V regular and BCA Sem-VI backlog).
- 10/12/2026, Session III, offline (02:30 PM – 04:30 PM): 70 candidates in 3 classrooms (Final Year Sem-VII, Agri Engg and Food Tech).
- 11/12/2026, Session I, offline (09:30 AM – 11:30 AM): 564 candidates in 18 classrooms (Sem-III regular and Sem-III / IV backlog).
- 11/12/2026, Session II, offline (12:00 PM – 02:00 PM): 343 candidates in 12 classrooms (Sem-V regular and Sem-V / VI backlog).
- 11/12/2026, Session II, online (12:00 PM – 01:00 PM, reporting 11:30 AM): 173 B.Tech CSE candidates, Elective-I (Information Network Security), in 10 computer labs.
- 11/12/2026, Session III, online (02:30 PM – 04:30 PM, reporting 02:00 PM): 221 candidates (B.Tech CSE 143, AIML 51, DS 27), MOOC-II Introduction to Large Language Models, in 12 computer labs.
- 14/12/2026, Session I, offline (09:30 AM – 11:30 AM): 382 candidates in 13 classrooms (Sem-III regular and Sem-III / IV backlog).
- 14/12/2026, Session II, offline (12:00 PM – 02:00 PM): 163 candidates in 6 classrooms (Sem-V regular and Sem-V / VI backlog).
- 14/12/2026, Session III, offline (02:30 PM – 04:30 PM): 70 candidates in 3 classrooms (Final Year Sem-VII, Agri Engg and Food Tech; one student without PRN not listed).
- 15/12/2026, Session I, offline (09:30 AM – 11:30 AM): 412 candidates in 14 classrooms (Sem-III regular and Sem-III / IV backlog).
- 15/12/2026, Session II, offline (12:00 PM – 02:00 PM): 517 candidates in 17 classrooms (Sem-V regular and Sem-V / VI backlog; BCA Elective-I in CR-20 to CR-22).
- 16/12/2026, Session I, offline (09:30 AM – 11:30 AM): 299 candidates in 11 classrooms (Sem-III regular and Sem-III / IV backlog).
- 16/12/2026, Session II, offline (12:00 PM – 02:00 PM): 160 candidates in 6 classrooms (Sem-V regular and Sem-VI backlog).

An online session has `"mode": "Online"`; the page then shows only the Computer Lab instead of Classroom and Bench No.
- 16/12/2026 Session III (02:30 PM – 04:30 PM): B.Tech Agricultural Engineering Sem-VII, Landscape Irrigation Design and Management (34 students, CR-37 & CR-38).
- 17/12/2026 Session I (09:30 AM – 11:30 AM): 179 students (Sem-III regular: B.Sc. DS, BCA, MCA; backlog: CSE, BCA, AE, FT, MBA-ABM), CR-37 to CR-33.
- 17/12/2026 Online (computer labs): 09:30–10:30 AM B.Tech CSE BTCSE032304 (141) + B.Tech DS BTDS032304 (71); 10:45–11:45 AM B.Tech AIML BTAIML032304 (164); 12:15–01:15 PM MCA (Sandwich) MCAS012301 (204).
- 17/12/2026 Session II (12:00 PM – 02:00 PM) Offline: B.Tech Food Technology BTFT013604 New Food Product Development (Backlog), 1 student, CR-37.
- 17/12/2026 Session II (12:00 PM – 02:00 PM) Offline updated to full list: 515 PRNs in CR-37 to CR-22 (CSE C# .Net, AIML/DS Big Data Analytics, B.Sc. DS, BCA, plus 3 backlog).
- 18/12/2026 Session I (09:30 AM – 11:30 AM) Offline: BCA Sem-IV backlog BCA022404 Introduction to Internet of Things, 1 student, CR-37.
- 18/12/2026 Session I updated to full list: 329 PRNs in CR-37 to CR-28 (Sem-III regular, Sem-III/IV backlog in CR-37/38).
- 18/12/2026 Session I: backlog block re-ordered by programme (BCA student moved from CR-37/1 to CR-38/9); CR-39 onward unchanged.
- 18/12/2026 Session I: backlog courses split 4 + 4 (CR-37: 20, CR-38: 19), whole courses per room.
- 18/12/2026 Session I: backlog as directed - CR-37: AIML/DS Intro to ML + BCA IoT (17); CR-38: CSE RDBMS, Agri, Food Tech, BBA, MBA-ABM (22).
- 18/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 166 PRNs in CR-37 to CR-32 (Agri Drainage Engg., Food Tech FQSSC, BBA Corporate Accounting, BCA Sem-VI backlog in CR-37).
- 18/12/2026 Session II: 2 BCA students shown with both papers (Cyber Security and Computational Mathematics), same bench.
- 18/12/2026 Session I: restored to the seating already shared with students (BCA IoT at CR-37/1, CSE RDBMS CR-37/2-17, AIML ML CR-37/18-20 & CR-38/1-12).
- 18/12/2026 Session III (02:30 PM – 04:30 PM) Offline: B.Tech Agri. Engg. Sem-VII AE004702 Food Packaging Technology, 34 students (CR-37: 20, CR-38: 14).
- 19/12/2026 Session I (09:30 AM – 11:30 AM): 568 students, CR-37–CR-40, CR-31–33, CR-25–29, CR-19–22 and CR-24 (Saturday additional classroom).
- 19/12/2026 Online (from consolidated seating plan): Session I 09:30–10:30 AM MCA (S) MERN Stack, 204 students (Labs 1–9, 13, 14); Session II 12:00–01:00 PM SY AIML Image Processing 164 (Labs 1–9) and SY DS ELE-I Data Mining 71 (Labs 13–15).
- 19/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 255 students in CR-37–40, CR-31–33, CR-29 (CSE Big Data 173, BCA Computational Mathematics 81, Food Tech Sem-VI backlog 1 at CR-37/1).
- 19/12/2026 Online: replaced with the Revised consolidated plan. Session I 09:30–10:30 AM MCA (S) MERN Stack 204 (unchanged); Session II 12:00–01:00 PM Image Processing 185 (Labs 1–9, 13) and ELE-I Data Mining 56 (Labs 14–15).
- 21/12/2026 Session I (09:30 AM – 11:30 AM) Offline: 319 students in CR-37–40, CR-31–33, CR-29, CR-25, CR-26 (Sem-III regular; AE/FT backlog CR-37, CSE Java & AIML R Programming backlog CR-38).
- 21/12/2026 Session I: re-allocated so no student repeats an earlier room+bench; backlog spread over CR-37 (Agri), CR-38 (FT), CR-39 (CSE Java), CR-40 (AIML R Prog.).
- 21/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 141 students in CR-37, CR-38, CR-39, CR-29 (BBA Taxation, FT Elective-I, Agri Farm Machinery-I, CSE Blockchain backlog CR-38/30).
- 21/12/2026 Session III (02:30 PM – 04:30 PM) Offline: B.Tech Agri. Engg. Sem-VII AE004704 Flood and Control Measures, 34 students in CR-29.
- 21/12/2026 Session III: moved to ground floor, CR-39 (20) and CR-40 (14).
- 22/12/2026 Session I (09:30 AM – 11:30 AM) Offline: 2 backlog students in CR-40 (Agri Watershed Hydrology, AIML Theory of Computation).
- 22/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 1 Food Tech Sem-VI backlog student (Elective-II) in CR-38.
- 22/12/2026 Session II: moved to CR-40, Bench 1.
- 23/12/2026 Session I (09:30 AM – 11:30 AM) Offline: 173 students in CR-37–40 and CR-29 (Agri Machine Design, MBA/ABM/PHM, BBA).
- 23/12/2026 Session I: CR-29 not used; BBA moved to CR-31 and CR-32.
- 23/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 70 students in CR-37–39 (Agri Renewable Power Sources, BBA Services Marketing).
- 23/12/2026 Session III (02:30 PM – 04:30 PM) Offline: Agri Engg. Sem-VII AE004706 Python Programming, 34 students, CR-38 (17) and CR-37 (17); no student repeats an earlier bench number.
- 28/12/2026 Session I (09:30 AM – 11:30 AM) Offline: 94 students in CR-37–40 (Agri Engg. Maths-III, MBA Security Analysis incl. 1 backlog); BBA MOOC list excluded as instructed.
- 28/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 105 students in CR-37–40 (Agri Engg. Sem-V Dairy & Food Engg.; Sem-I backlogs spread over all 4 ground-floor rooms).
- 28/12/2026 Session III (02:30 PM – 04:30 PM) Offline: 42 Sem-II backlog students (with PRN) in CR-37–40; 4 BCA students with PRN awaited are on the sheets only.
- 28/12/2026 Session III: PRNs added for the 4 BCA students (from earlier suspension lists); 46 students on the site.
- 28/12/2026 Session II: added BBA Sem-V Compensation Management (17 students) as a separate block in CR-31; earlier seats unchanged.
- 29/12/2026 Session I (09:30 AM – 11:30 AM) Offline: 1 Agri Engg. Sem-IV backlog student (Theory of Structures) in CR-37.
- 29/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 47 Sem-I backlog students in CR-37–40.
- 29/12/2026 Session II: added 47 First Year Engineering Physics (2025 batch) backlog students in spare benches of CR-38/39/40; earlier seats unchanged.
- 29/12/2026 Session III (02:30 PM – 04:30 PM) Offline: 67 Sem-II backlog students in CR-37–40.
- 29/12/2026 Session III: added 18 First Year Operating System backlog students (CR-38 Benches 16–30, CR-39 Benches 13–15); earlier seats unchanged.
- 29/12/2026 Session III: re-allocated 85 students into 3 classrooms (CR-37, CR-38, CR-39) with courses balanced per room.
- 29/12/2026 Session II: added 15 First Year Operating System (Sem-I, 2025 batch) students in CR-40 Benches 14–28; earlier seats unchanged.
- 29/12/2026 Session II: added 1 MCA Java Programming backlog student in CR-40 Bench 29.
- 30/12/2026 Session I (09:30 AM – 11:30 AM) Offline: 97 Sem-III regular students (AE Communication Skills & PD, MBA Warehouse & Inventory Mgmt) in CR-37–40.
- 30/12/2026 Session I: re-allotted per user: AE 25 (CR-37) + 24 (CR-38), MBA 24 (CR-39) + 24 (CR-40).
- 30/12/2026 Session I: added BBA Sem-III Health and Wellness (50) in CR-31 (25) and CR-32 (25); earlier seats unchanged.
- 30/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 113 students in 4 classrooms (minimum blocks, 30 per room). CR-37: First Year backlog Engg. Chemistry, Software Engg., B.Sc. DS, BCA, MCA(S), M.Sc. Chem (29). CR-38: Agri Crop Production, Food Tech, BBA Financial Accounting 2025 batch + Agri AI in Agriculture 1-17 (30). CR-39: AI in Agriculture (30). CR-40: AI in Agriculture incl. 1 backlog (7) + BBA Sem-V HRIS (17).
- 30/12/2026 Session III (02:30 PM – 04:30 PM): AE001104 Principles of Soil Science (2 students, CR-37), rescheduled from 12:00 PM by notice.
- 31/12/2026 Session I (09:30 AM – 11:30 AM) Offline: 100 students in CR-37–40 (AE Engg. Properties 49 + 3 backlog in CR-37/38; MBA Strategic Supply Chain Mgmt 24 + 24 in CR-39/40).
- 31/12/2026 Session II (12:00 PM – 02:00 PM) Offline: 82 students in CR-37–39 (AE Watershed Planning 30 + 23; Sem-I backlogs 12 + BBA Brand Management 17 in CR-39).
- 31/12/2026 Session III (02:30 PM – 04:30 PM) Offline: 14 Sem-II backlog students in CR-37.
- 01/01/2027 Session I (09:30 AM – 11:30 AM) Offline: 20 students in CR-37 (20).
- 01/01/2027 Session II (12:00 PM – 02:00 PM) Offline: 30 students in CR-37 (30).
- 01/01/2027 Session III (02:30 PM – 04:30 PM) Offline: 31 students in CR-37 (16), CR-38 (15).
- 02/01/2027 Session I (09:30 AM – 11:30 AM) Offline: 55 students in CR-37 (28), CR-38 (27).
- 02/01/2027 Session II (12:00 PM – 02:00 PM) Offline: 147 students in CR-37 (30), CR-38 (30), CR-39 (30), CR-40 (30), CR-31 (27).
- 02/01/2027 Session III (02:30 PM – 04:30 PM) Offline: 103 students in CR-37 (30), CR-38 (30), CR-39 (30), CR-40 (13).
- 04/01/2027 Session I (09:30 AM – 11:30 AM) Offline: 44 students in CR-37 (22), CR-38 (22).
- 04/01/2027 Session II (12:00 PM – 02:00 PM) Offline: 45 students in CR-37 (25), CR-38 (20).
- 04/01/2027 Session III (02:30 PM – 04:30 PM) Offline: 51 students in CR-37 (30), CR-38 (21).
- 05/01/2027 Session II (12:00 PM – 02:00 PM) Offline: 23 students in CR-37 (23).
- 05/01/2027 Session III (02:30 PM – 04:30 PM) Offline: 18 students in CR-37 (18).
- ESE January 2027 time table (DYP-ATU/Exam/986 dated 01/01/2027) added at docs/ESE_Time_Table_January_2027.pdf and linked on the page.
