**Project Data Representation and Querying**

***

* ATU
* Digital Media 
* 4th Year
* Connal Reilly
* G00388527

***
About
***
This is a CRUD application built using the MERN stack (MongoDB, Express, React and Node.js), I used AXIOS to handle all HTTP requests, created a backend API and Frontend to allow users enter data, to keep track of their electricity usage, they can see all the records, edit and delete. I added an extra search functionality that will search the database through the API from user input, this used AXIOS and react hooks to retrieve the data for the user.

I added machine learning to the project, when a user enters their electricity data, the data gets sent to the database, it then gets passed to a machine learning algorithm using linear regression, it uses two variables, the week and the amount, it calculates a prediction of next week based on the previous peaks and dips in usage. I used tensorflow.js(googles machine learning) to do this. The algorithm first trains from the data provided, then it makes a prediction on the next weeks usage, less the previous week. Every time a user enters new data, this process is preformed.  Then a calculation is preformed to cost the usage by the average unit rate. User data was entered on the front end, processing done on the backend, then result was passed to the front end. I handled errors all throughout the application to make it easier to maintain. 

I wrote the whole project using reacts functional components, I thought this was a more efficient and concise way to build the application, I was able to build the application in much less code than OOP. I used react hooks and passed data to components using props. React now recommends this way of programming, it adds advantages for testing, maintainability, readability and debugging. While OOP would still offer more functionality for bigger applications, I thought functional programming solved this particular problem more efficiently. 

I used bootstrap for the front end design, using a carousel to display different providers prices, I used bootstrap forms throughout, this created a consistent design that flowed throughout the application. I used HTML 5 validation to require fields on the form.

I used mongoose to communicate with MongoDB, I separated out the connection in the file architecture as I thought this would reduce the complexity of the server.js file and make it easier to maintain. 

The APP is fully functional and all sections are working.

***
User Guide
***

* Start frontend application by typing npm start in projects cmd directory 
* Frontend will start at http://localhost:3000/
* In the backend folder, open cmd directory and type node server.js 
* Backend will start at http://localhost:4000/
* Go to "ADD" in the navigation, user can enter, week(number) usage(number) company(string) and date(date).
* Sample data has been added to the DB, when entering data, enter 12 for week. 11 weeks have been added already. Enter number between 100-500 for best results. The machine learning algorithm works off linear data. The next entry should be week 12.
* User will get an alert prompt if successful and prediction will be made.
* Display component will display records in the database.
* User can delete and edit records from the display page.
* User can search the database entries by searching for electricity companies from the home page.

(With only a small dataset the results will not be very efficient, the algorithm needs to be trained on bigger data sets. The implementation within the MERN stack would be the exact same way so I thought this was a good showcase of using machine learning within the MERN stack, and shows the added value that can be harnessed out of a small application)

The solution was custom made for my application using tensorflow.js resources, there is not many resources for this online as more people choose to build machine learning applications in python but it goes to show how powerful the MERN stack can be by using a combination of libraries and resources. 

***
Extras Added
***

* All components completed as functional components 
* Search function
* Machine Learning using linear regression 
* Error Handling
* Efficient Coding

***
Technology used

***

* React.js (Hooks, router-dom, bootstrap)
* MongoDB
* Express
* Node.js (tensorflow.js)
* Mongoose
* AXIOS (HTTP)

Dependency installs

* Node.js - Tensorflow.js, mongodb/mongoose,
* React - Router-dom, bootstrap, axios

***
Tools
***

* Visual Studio Code
* Github 

***
Resources
***

* https://www.tensorflow.org/js/tutorials
* https://curiousily.com/posts/predicting-house-prices-using-linear-regression-with-tensorflow-js/
* http://www.stat.yale.edu/Courses/1997-98/101/linreg.htm
* Artificial Intelligence in Javascript - Google Tensorflow Node JS Tutorial - https://www.youtube.com/watch?v=P95P7IeO3-I
* https://reactjs.org/docs/hooks-intro.html
* https://reactjs.org/docs/components-and-props.html
* https://www.geeksforgeeks.org/reactjs-functional-components/
* https://developers.google.com/machine-learning/crash-course





