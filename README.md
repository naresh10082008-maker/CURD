
# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 08-12-2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
from django.db import models


class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
    from django.shortcuts import render, redirect, get_object_or_404
from .models import Student


def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})


def add(request):
    if request.method == 'POST':
        Student.objects.create(
            name=request.POST['name'],
            email=request.POST['email'],
        )
    return redirect('home')


def update(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()
        return redirect('home')
    return render(request, 'update.html', {'student': student})


def delete(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.delete()
    return redirect('home')



## OUTPUT

<img width="1915" height="967" alt="Screenshot 2026-12-08 091142" src="https://github.com/user-attachments/assets/f66f3e68-ba8a-4c4f-885a-09c0b726acb6" />
<img width="1915" height="945" alt="Screenshot 2026-12-08 091238" src="https://github.com/user-attachments/assets/283d17ac-4af1-4d1c-90c9-21f7c271d70b" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


