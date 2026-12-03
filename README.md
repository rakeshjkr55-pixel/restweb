# Ex.07 Restaurant Website
## Date:03/12/2026
Reg No: 26011138
## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
# restaurant/views.py

from django.shortcuts import render


def home(request):

    return render(request, 'home.html')

def menu(request):

    return render(request, 'menu.html')

def administration(request):

    return render(request, 'administration.html')

def contact(request):

    return render(request, 'contact.html')
    # exp5/urls.py
from django.contrib import admin


from django.urls import path
from restaurant import views


urlpatterns = [

    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('menu/', views.menu, name='menu'),
    path('administration/', views.administration, name='administration'),
    path('contact/', views.contact, name='contact'),
]
from django.db import models


class FoodItem(models.Model):


    name = models.CharField(max_length=100)
    description = models.TextField()
    price = models.DecimalField(max_digits=8, decimal_places=2)

    def __str__(self):
        return self.name
        from django.contrib import admin
from .models import FoodItem


admin.site.register(FoodItem)

from django.urls import path


from . import views

urlpatterns = [

    path('', views.home, name='home'),
    path('menu/', views.menu, name='menu'),
    path('administration/', views.administration, name='administration'),
    path('contact/', views.contact, name='contact'),
]
from django.shortcuts import render



def home(request):

    return render(request, 'home.html')

def menu(request):

    return render(request, 'menu.html')

def administration(request):


    return render(request, 'administration.html')

def contact(request):

    return render(request, 'contact.html')
    from django.apps import AppConfig

class RestaurantConfig(AppConfig):

    default_auto_field = 'django.db.models.BigAutoField'
    name = 'restaurant'
    from django import forms

class ContactForm(forms.Form):

    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    subject = forms.CharField(max_length=150)
    message = forms.CharField(widget=forms.Textarea)
    from django.test import TestCase
from django.urls import reverse

class RestaurantPageTests(TestCase):


    def test_home_page(self):
        response = self.client.get('/')
        self.assertEqual(response.status_code, 200)

    def test_menu_page(self):
        response = self.client.get('/menu/')
        self.assertEqual(response.status_code, 200)

    def test_contact_page(self):
        response = self.client.get('/contact/')
        self.assertEqual(response.status_code, 200)
        from django.urls import path
from . import views

urlpatterns = [

    path('', views.home, name='home'),
    path('menu/', views.menu, name='menu'),
    path('administration/', views.administration, name='administration'),
    path('contact/', views.contact, name='contact'),
]


## OUTPUT:
<img width="1908" height="966" alt="Screenshot 2026-12-03 221714" src="https://github.com/user-attachments/assets/cc3d1d40-6481-4267-ac4b-fd05bef5678c" />
<img width="1911" height="966" alt="Screenshot 2026-12-03 221800" src="https://github.com/user-attachments/assets/ed3ce011-dca0-4932-ae50-0d4cf01e6a2f" />
<img width="1916" height="967" alt="Screenshot 2026-12-03 221731" src="https://github.com/user-attachments/assets/fb1e5552-c1c7-4e43-afd4-b4a72284d112" />
<img width="1902" height="966" alt="Screenshot 2026-12-03 221815" src="https://github.com/user-attachments/assets/88a9c75c-c52e-4553-8439-8e869df5e747" />



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
