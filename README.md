# Full-Stack Integration Analysis

## CORS Explained & MERN Stack Apps

A Cross-Origin Resource Sharing (CORS) is a security feature that prevents web applications running on one origin to have permission to access data from a server on a different origin. For example, if we have a user web application running on http://app.userapp.com or http://localhost:3000 and a server running on http://api.userapp.com or http://localhost:5000, a CORS error will occur. This is due to the difference in origin of the request, and exactly the reason as to why MERN stack applications with separate client and server repositories will encounter this error. When the backend and frontend are deployed on different platforms, their origins will be different. 

Two Strategies to resolve CORS issues during **local development** include:

1. Combining the Backend and Frontend (): 
    - Build your React Application. 
    - Take the `dist` folder and copy it into your backend express application.
    - Directly serve the static front end application via a route. 
    ```JS
    app.use(express.static('dist'))
    ```
    *Downfall: You will have to rebuild and update the dist directory whenever a change is made to the frontend.*

2. Using a Proxy & CORS Middleware
    - Frontend: Within your Vite Application, update your vite config with proxy paramter.
        ```JS
        export default defineConfiG({
            server:{
                proxy:{
                    '/api': 'http://localhost:3000' 
                    //       ^ Your backend's origin
                }
            }
            plugins: [react()]
        })

        ```
    - Frontend: When fetching via axios or fetch, you can now directly ask for paths without the prefixed origin because now the CORS feature believes we're on the same origin. Example: 
    ```JS 
    axios.get('/api/users') //<-- No origin included. :)
    ```

## Environment Management: dotenv package

Hardcoding API URLs directly into client-side React code is bad practice, it makes your applically unsecure and inflexible. To remedy this, it is best to use dotenv. Dotenv is a node package that allows the use of a `.env` file which contains sensitive information such as URLs, API Keys, Database connections, and more. You can use `.env` files for the client (frontend) and the server (backend). You can load these variables, containing the information, using `process.env.VARIABLE_NAME_HERE`

## Data Fetching Trade-offs : Axios VS Fetch Advantage

One key advantage to using the axios library over the fetch API for complex applications is that axios automatically transforms the response data to JSON. In contrast, the fetch API requires you to explicitly recieve the data, then transform it to JSON for use. Axios reduce the neccessary steps for a full fetch HTTP request by doing it for us in background, and allowing us to access that data through dot notation such as `response.data`.


## Resources

**Perscholas** | Unifying User Interfaces with Web Applications | Lessons 1-3

[Avoiding Cross-Origin Issues While Hosting Full Projects](https://dev.to/arunangshu_das/avoiding-cross-origin-issues-while-hosting-full-projects-1gi8)

[The Ultimate Guide to Setting Up Your Dev Environment for CORS and Live APIs](https://www.wisp.blog/blog/the-ultimate-guide-to-setting-up-your-dev-environment-for-cors-and-live-apis) 

[React Proxy | Easiest Fix to CORS Error ](https://youtu.be/N4yUiQiTvwU?feature=shared)