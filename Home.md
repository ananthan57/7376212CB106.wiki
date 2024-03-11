STEP 1 : Install Visual Studio code and golang

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/1ccec6a7-db8e-441a-82d0-a31a883d4e5a)

STEP 2 : Check the version of Golang in command prompt

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/603686a5-d25c-4081-8d8f-11a1842ccdfb)

STEP 3 : Now to extension the Golang in vscode

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/a9b9a9e6-ca7e-4668-80fe-f56a4f940a7a)

STEP 4 : Install postman and create a account in postman

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/38ea6a21-1350-4852-9981-0f4041f5c0b8)
 
STEP 5 : Install Docker Desktop and create a account by personal Gmail

STEP 6 : Get started with first program in golang Hello world

            * First ,we open Vscode and create a folder 

                  1. In that folder create a folder directory  with name hello in that hello folder to create a file with name **hello.go**

                  2. In that hello.go file write a program for hello world by with help of learn below given tutorial by official golang website tutorial. 

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/c5649a55-0c6c-4ee7-b2e8-facbdf89c835)


           * After finish the code ,open terminal to run the below code

                 1. go run hello.go
                 
                         * After run this command it will create a executable file called  **hello.exe**

                 2. go build hello.go

                        *  It will show the output of the program.
![image](https://github.com/ananthan57/7376212CB106/assets/103254249/d309cb58-33e6-4017-abd2-c3861c6d6558)

STEP 7 : Next, Call code in external package the code are in below

           * We open terminal and written go mod init hello

                    It will create a file go.mod and go.sum

           * go mod tidy

 
                   It will download the necessary packages

           * ./hello.exe

                  While run this code it will the output with a help of executable file.

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/cb61680f-c73a-4d52-bcbb-3f4f770ef8b3)

STEP 8 : Next Creating a new file directory called greetings

           1. To create a new file called greetings .go

               > package greetings

                 import "fmt"

                 // Hello returns a greeting for the named person.

                 func Hello(name string) string {
	
                  // Return a greeting that embeds the name in a message.
	
                  message := fmt.Sprintf("Hi, %v. Welcome!", name)
	
                  return message }

           2.To run this code , **go mod init example.com/greetings**

                        go: creating new go.mod: module example.com/greetings

               * In that it will create ,it will create a go.mod
       
           3. After that we must done some modify in hello.go

                    > package main

                     import (
	
                             "fmt"

	                     "example.com/greetings"

                    )

                   func main() {
	
                   // Get a greeting message and print it.
	
                   message := greetings.Hello("Duplesis")
	
                   fmt.Println(message)}

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/f16a5c19-002c-477f-af8f-84193b3e93e2)


            * After that we run that code => go mod init example.com/greetings

                   * **go run hello.go**

                         *  After run this code it will show output of concatenate of both hello and greetings,go file, it's like a string concatenate.

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/ce3af4eb-356b-449a-8edb-b1a402a9ae27)

STEP 9 : Create a http.server directory and create a main.go file 

           * It is to access a localhost server of the file. In that file we create flow-control for helloworld, name, registernumber, department,favourite color.

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/19450e48-566e-4161-828b-b990f9f8f91f)

Program run in chrome localhost:8080

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/33359299-b6dd-435b-806e-243adfdcdcfe)

STEP 10 : In that previous the program run in localhost , now we can do copy the link for localhost that is above run like , we can paste that like into 
postman.
 
             * postman is one type of API Testing tool.

![image](https://github.com/ananthan57/7376212CB106/assets/103254249/21ec5637-9359-4ff0-85d4-3e9aeb56945d)

       1. In that above image tell us to get the details from localhost with a help of "GET" Method.

STEP 11 :  Next we want do push them into Docker Hub

            1. First, We want to install a docker desktop and run them.

            2. Create a Dockerfile in http-server directory and run the below code

            docker build -t 7376212cb106 .

            docker images

            docker run -p 8080:8080 -t 7376212cb106

![ss](https://github.com/ananthan57/7376212CB106/assets/103254249/6dd2cfb3-174e-4612-85db-6ded4f985795)


         3. Next we want to create new Dockerfile and run below commands

              docker build -t 7376212cb106-multistage .

               docker images

               docker run -p 8080:8080 -t 7376212cb106-multistage
 
                   * In that second file running completed the size of the image was reduced(it was 25 Mb)

         4. After we can login and push them into Docker hub by following commands,

                docker login

                docker tag 7376212cb106 ananthan246/golang

                docker push ananthan246/golang 

              * After run above commands,

                   
![Screenshot 2024-03-11 092125](https://github.com/ananthan57/7376212CB106/assets/103254249/49202bdd-c026-4aa1-8ed3-0b7ef8177a4a)

![Screenshot 2024-03-11 093336](https://github.com/ananthan57/7376212CB106/assets/103254249/455bd790-cca1-48eb-9320-adfbd6ef8563)


                







