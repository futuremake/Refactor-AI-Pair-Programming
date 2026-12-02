# Revature - Refactor-AI-Pair-Programming-Assignment

By Ernest Niiquaye

Started on November 3rd, 2026, at 5:00pm

## November 3rd, 2026:

In this project, Developer Ernest Niiquaye has been given a small inventory dashboard application to fix. It includes a FastAPI Backend and a plain html/JavaScript Frontend. The developer is unfamiliar with the "FastAPI" backend framework. "GitHub Copilot" may be used to help with finding and identifying the problem(s) There are at least 6 problems in the app that need fixing.

1. The project was started. The "database.py" and 
    "main.py" files were inspected on the backend directory, and the "app.js" and "index.html" files were inspected on the frontend directory. Notes about them and their possible problems were recorded in an external file before any code was run. The folder remained in "Restricted Mode" in Visual Studio Code, so "Github Copilot" was not used yet.

2. The "requirements.txt" file was used to install
    "FastAPI" and "uvicorn[standard]" as required project dependencies. However, when trying to run "uvicorn main:app --reload --port 8000", this following error appeared:


    uvicorn : The term 'uvicorn' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a 
    path was included, verify that the path is correct and try again.
    At line:1 char:1
    + uvicorn main:app --reload --port 8000
    + ~~~~~~~
        + CategoryInfo          : ObjectNotFound: (uvicorn:String) [], CommandNotFoundException
        + FullyQualifiedErrorId : CommandNotFoundException


    The developer Reviewed the "requirements.txt" installation in the terminal to search for answers. This is what he found:

    WARNING: The script uvicorn.exe is installed in 'C:\Users\eniiq\AppData\Roaming\Python\Python313\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.

    The developer will attempt to add the directory to "PATH", and see if that fixes the problem.

3. The problem with "uvicorn" was solved by adding the directory to path in "Environment Variables: User Variables", closing 
    the folder in Visual Studio Code, then closing Visual Studio Code. When the folder was reopened in Visual Studio Code, it worked! The following link was used to help with finding the solution:
    
        https://discuss.python.org/t/adding-created-python-scripts-to-path-and-using-them-wherever/46554

     Also, The developer found out how to turn GitHub Copilot's code suggestions off to prevent accidental usage, with this following link:
    
        https://github.com/orgs/community/discussions/138225

## November 4th, 2026:

1. The First Problem: GitHub Copilot's First suggestion worked to get rid of one of the errors in the browser console, the Typo Error. there are still 6 other problems in the bowser console to fix though.

2. The Second Problem: GitHub Copilot also suggested using "CORSMiddleware" from FastAPI to resolve the CORS problem. A follow-up question revealed that CORSMiddleware "adds the CORS response headers browsers look for when a page requests data from a different origin." The middleware code was added between the code that starts up the app and the route definitions, with an extra origin added for "http://localhost:5500". That, in addition to the typo fix, populated the "Low-Stock (Under 50 Units)" section. However, there are still problems. In the "Category Summary" section, there are no items. And, the unit price in the "Low-Stock (Under 50 Units)" section is undefined. More work needs to be done.

3. The Third Problem: Populating the "Category Summary" table. GitHub Copilot revealed that although the frontend was communicating with the backend code well, the backend code was having problems with processing "None" item quantites in the database. That created a hidden bug that kept the "Category Summary" table from being populated. The bug was fixed by replacing all 'None' values with '0' values. Fixing that bug on lines 57-61 in "main.py", in the "get_summary()" function populated the table! :) However, the "Low-Stock (Under 50 Units)" section still has undefined unit prices. More work needs to be done.

4. The Fourth Problem: The “Low-Stock (Under 50 Units)” section of the app has items with missing “unit costs”. on GitHub Copilot's suggestion, the frontend code logic was requesting the unit cost as 'unitCost' instead of 'unit_cost' in the "loadLowStock()" function. Correcting that showed the unit costs.

5. The Fifth Problem: When the app is run, in the “Category Summary” table, in the “Item Count” column, only the number of rows in the database that have a certain category are counted, instead of the number of items in the category. GitHub Copilot suggested that the backend logic for getting the item quantities was counting "product records" from the database, instead of the total number of units in stock. Once that bug was fixed, the correct quantities were shown on the app. Products with 'None' quantities were replaced with '0' values in the calculations. 

6. The Sixth Problem: When the app is run, in the “Low-Stock (Under 50 Units)” Section, there are items that have quantities of 50 units or more being listed. Plus, the items’ unit costs are all less than 50 US dollars. GitHub Copilot suggested that the data in the backend that is sent to the frontend into the "Low-Stock (Under 50 Units)" section needs to be updated. That update in the function "get_low_stock()" in "app.py" worked to show the products with the correct number of quantities. The App works fully well now, thanks to GitHub Copilot's Pair-Programing help. (:D)
