I am using Karma-Jasmine for unit testing of this project. I am also using gulp as package manager.
See, there is a test folder. You can add your desired testing script inside it. For now, I have given a file DemoSpec.js for your understanding.

After writing your test code inside test folder, now you have to test it using gulp.
Go to the project directory using command prompt and Write following command:

**gulp test**

This will give you following output.

    Haider Siddiq Bilas@DESKTOP-A9EMMIT D:\JS_Stack_Test\github\bil_js_starter_project\js_typescript_webpack_starter                                                                        
    > gulp test                                                                                 
    [11:02:03] Using gulpfile D:\JS_Stack_Test\github\bil_js_starter_project\js_typescript_webpack_starter\gulpfile.js                                                                      
    [11:02:03] Starting 'test'...                                                               
    19 09 2016 11:02:03.357:INFO [karma]: Karma v1.3.0 server started at http://localhost:9876/ 
    19 09 2016 11:02:03.360:INFO [launcher]: Launching browser PhantomJS with unlimited concurrency                                                                                         
    19 09 2016 11:02:03.370:INFO [launcher]: Starting browser PhantomJS                         
    19 09 2016 11:02:05.030:INFO [PhantomJS 2.1.1 (Windows 8 0.0.0)]: Connected on socket /#CNBy
    X2LSEymkYILKAAAA with id 32353836                                                           
                                                                                            
    A Demo testing suit                                                                       
    √is made by Abu Haider Siddiq Bilas                                                     
                                                                                            
    PhantomJS 2.1.1 (Windows 8 0.0.0): Executed 1 of 1 SUCCESS (0.004 secs / 0.002 secs)        
    TOTAL: 1 SUCCESS                                                                            
                                                                                            
    [11:02:05] Finished 'test' after 1.86 s                                                 
                                                                                            