This project is a simple Todo API built with Django.
It demonstrates how to:

Set up a Python environment using venv

Structure a Django project and apps

Use Django ORM to define models and run migrations

Work with the Django admin site to manage data

The main model in this project is the Todo model, which has the following fields:

Field	Type	Description
id	AutoField (primary)	Unique ID for each Todo
title	CharField(max_length=200)	Title of the Todo
description	TextField (optional)	Optional details about the Todo
completed	BooleanField (default=False)	Marks whether the Todo is completed
created_at	DateTimeField(auto_now_add=True)	Timestamp when the Todo was created
updated_at	DateTimeField(auto_now=True)	Timestamp when the Todo was last updated
owner	ForeignKey(User, null=True, blank=True)	Optional owner linked to a Django user
Features

Isolated Python environment using venv

Supports PostgreSQL (or SQLite by default)

Todo model fully manageable through Django admin

Ability to create and test sample Todos using Django shell

Automatic migrations create database tables without writing SQL

