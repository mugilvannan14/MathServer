# Ex.04 Design a Website for Server Side Processing
## Date: 28/11/2026

## AIM:
 To design a website to calculate the power of a lamp filament in an incandescent bulb in the server side. 


## FORMULA:
P = I<sup>2</sup>R
<br> P --> Power (in watts)
<br> I --> Intensity
<br> R --> Resistance

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Create python programs for views and urls to perform server side processing.

### Step 5:
Create a HTML file to implement form based input and output.

### Step 6:
Publish the website in the given URL.

## PROGRAM :
```
<!DOCTYPE html> 
<html>
 <head> 
    <meta charset='utf-8'>
    <meta http-equiv='X-UA-Compatible' content='IE=edge'> 
    <title>Area of Surface</title> 
    <meta name='viewport' content='width=device-width, initial-scale=1'> 
    <style type="text/css"> 
    body {    background-color: #00ff11; } .edge {    width: 100%;    padding-top: 250px;    text-align: center; } .box {    display: inline-block;    border: thick dashed #ffffff;    width: 500px;    min-height: 300px;    font-size: 20px;    background-color: rgb(23, 53, 222); } .formelt {    color: rgb(9, 10, 11);    text-align: center;    margin-top: 7px;    margin-bottom: 6px; } h1 {    color: rgb(227, 176, 11);    padding-top: 20px; }
    </style> 
    </head> 
    <body>
         <div class="edge">    
            <div class="box">        
                <h1>Surface area of a Right Cylinder</h1>   
                <form method="POST">            {% csrf_token %}            
                    <div class="formelt">                
                        Radius: <input type="text" name="radius" value="{{r}}">m<br/>            
                    </div>            
                    <div class="formelt">                
                        Height: <input type="text" name="height" value="{{h}}">m<br/>            
                    </div>            
                    <div class="formelt">                
                        <input type="submit" value="Calculate"><br/>            
                    </div>            
                    <div class="formelt">                
                        Area: <input type="text" name="area" value="{{area}}">m<sup>2</sup><br/>            
                    </div>        
                </form>    
            </div> </div> 
        </body> 
        </html>

```

## SERVER SIDE PROCESSING:

<img width="1636" height="382" alt="Screenshot 2026-12-01 154232" src="https://github.com/user-attachments/assets/1de24e09-5ab7-45b0-9c7a-e753907e8a94" />

## HOMEPAGE:
<img width="1622" height="602" alt="Screenshot 2026-12-01 152344" src="https://github.com/user-attachments/assets/02fc1321-f4a2-4aaa-881e-f9288a47f35c" />


## RESULT:
The program for performing server side processing is completed successfully.
