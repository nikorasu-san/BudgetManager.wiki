https://docs.google.com/spreadsheets/d/1T4lxO5qxBDubpQov-PL11t8UwWPkkhQTQt_slNi_QRY/edit#gid=0

METHOD / Path / REQ  / RESPONSE 

GET /login → // → res. Signup.handlebars

POST /login → body {email,password} → res.redirect to /dashboard or send error/JSON-false

POST /signup →  / body {preferredName,email,phoneNumber,password} → redirect to /dashboard or send error/JSON false

GET /profile → /user id?/ → res. {preferredName, email, phoneNumber, monthlyIncome, catName [arr], catCaps [arr]}

PUT /profile → user id? body{preferredName, email, phoneNumber, monthlyIncome, password(optional),catName[arr]} / → res. JSON (true)

GET /entry → /user id/ →  entries.handlebar, res.{ user catNames[arr] *for form dropdown, events: WHERE user/thismonth [{description, date, catName, cat, amount, eventId}]})

POST /entry → body {userid,description,category,amount,isBill(revisit),date,isRecurring} →  (JSON - true event has been added, redirect to dashboard)

GET /bills → / user id?/  → res. Bills.handlebars, {[catNames], events: WHERE bills true = [{description, date, catName, cat, amount, eventId}] }

PUT /bills → / user id? Body {userid, description,categoryid,amount,date, eventId}/ → JSON true/false

PUT /bills/delete → event id, body {activeFlag - false}/ → JSON true/false 


## To be discussed:

GET /caps → / user id/ →  budget.handlebars, JSON {categoryid, catName, catCap, calc-spend-for-month})

POST /caps → / body {userid, description, categoryid,dueDate,amount}
