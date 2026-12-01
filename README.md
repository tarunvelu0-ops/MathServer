# Ex.03 Surface area of a Right cylinder
## Date:30//11/2026

## AIM:
 To design a website to calculate the power of a lamp filament in an incandescent bulb in the server side. 


## FORMULA:
A = 2πRH + 2πR<sup>2</sup>
<br> A --> Area  ( in m<sup>2</sup> )
<br> H --> Height
<br> R --> Radius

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
urls.py

from django.contrib import admin
from django.urls import path
from mathapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('areaofsurface/', views.surfacearea, name="areaofsurface"),
    path('', views.surfacearea, name="areaofsurfaceroot")
]

views.py

from django.shortcuts import render

def surfacearea(request):
    context = {}
    context['area'] = "0"
    context['r'] = "0"
    context['h'] = "0"

    if request.method == 'POST':
        print("POST method is used")

        print('request.POST:', request.POST)

        r = request.POST.get('radius', '0')
        h = request.POST.get('height', '0')
        print('radius =', r)
        print('height =', h)

        area = 2 * 3.14 * int(r) * int(h) + 2 * 3.14 * int(r) * int(r)
        context['area'] = area
        context['r'] = r
        context['h'] = h
        print('Area =', area)

    return render(request, 'mathapp/math.html', context)




```


## SERVER SIDE PROCESSING:
<img width="1145" height="305" alt="image" src="https://github.com/user-attachments/assets/061cacb2-d3d2-458c-ae54-9c7084681751" />


## HOMEPAGE:
<img width="1135" height="432" alt="image" src="https://github.com/user-attachments/assets/637e0e1c-b336-4b9b-8ea7-1a56baf76664" />



## RESULT:
The program for performing server side processing is completed successfully.
