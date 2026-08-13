# -CS-330-Computational-Graphics-and-Visualization.
CS 340 Portfolio Reflection

How do you write programs that are maintainable, readable, and adaptable?

Throughout this course, I learned that writing maintainable and readable programs requires keeping code organized and separating different responsibilities. One example of this was the CRUD Python module I created in Project One. Instead of putting all of the database commands directly into the dashboard code, I used the CRUD module to handle communication with MongoDB. I was then able to reuse that module when connecting the database to the dashboard in Project Two.

One advantage of this approach was that I did not have to rewrite the database code every time I needed information from MongoDB. It also made the program easier to understand because the database operations and dashboard code had separate purposes. If something needed to be changed, I could update one part of the program without having to change everything else. In the future, I could adapt a similar CRUD module for other applications that need to create, read, update, or delete information from a database.

How do you approach a problem as a computer scientist?

I approached the Grazioso Salvare project by breaking the requirements into smaller pieces instead of trying to build the entire application at once. I first needed to understand how the data was stored and how Python could communicate with MongoDB. After that was working, I could focus on retrieving the correct records and displaying the information through the dashboard.

This project felt different from some of my previous programming assignments because I had to think about how multiple parts of an application worked together. The database, Python code, dashboard widgets, filters, and visualizations all depended on each other. Testing each part separately helped me find problems without having to search through the entire application. In future database projects, I would continue breaking client requirements into smaller tasks, planning the database queries first, testing them with sample data, and then connecting them to the user interface.

What do computer scientists do, and why does it matter?

Computer scientists use technology and problem-solving skills to create systems that make information easier to store, process, and understand. This is important because organizations can have large amounts of data that are difficult to use without the right software.

For Grazioso Salvare, the dashboard turns the animal shelter data into information that can be searched, filtered, and viewed more easily. Instead of manually looking through large amounts of animal records, users can use the dashboard to identify animals that meet specific rescue requirements and view the results visually. A system like this can save employees time and help them make decisions using the information available in their database. This project helped me understand that computer science is not only about writing code. It is also about using code to solve practical problems and make people’s work more efficient.
