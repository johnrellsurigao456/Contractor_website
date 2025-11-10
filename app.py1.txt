from flask import Flask, render_template, request, redirect, url_for, session, flash
from datetime import datetime
import json
import os

app = Flask(__name__)
app.secret_key = 'your-secret-key-here-change-this'

# Simulated database (in-memory storage)
users = {}
projects = []
job_posts = []


@app.route('/')
def index():
    if 'user_id' not in session:
        return redirect(url_for('login'))
    return redirect(url_for('home'))


@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        email = request.form.get('email')
        password = request.form.get('password')

        if email in users and users[email]['password'] == password:
            session['user_id'] = email
            session['role'] = users[email]['role']
            session['name'] = users[email]['name']
            flash('Login successful!', 'success')
            return redirect(url_for('home'))
        else:
            flash('Invalid credentials!', 'error')

    return render_template('login.html')


@app.route('/signup', methods=['GET', 'POST'])
def signup():
    if request.method == 'POST':
        name = request.form.get('name')
        email = request.form.get('email')
        password = request.form.get('password')
        role = request.form.get('role')

        if email in users:
            flash('Email already exists!', 'error')
        else:
            users[email] = {
                'name': name,
                'password': password,
                'role': role,
                'created_at': datetime.now().strftime('%Y-%m-%d')
            }
            flash('Account created successfully! Please login.', 'success')
            return redirect(url_for('login'))

    return render_template('signup.html')


@app.route('/home')
def home():
    if 'user_id' not in session:
        return redirect(url_for('login'))

    # Sample completed projects
    if not projects:
        projects.extend([
            {
                'id': 1,
                'title': 'Modern House Construction',
                'description': 'Complete 2-story residential building in Cebu City',
                'image': 'https://images.unsplash.com/photo-1580587771525-78b9dba3b914?w=400',
                'completed_date': '2024-10-15',
                'contractor': 'John Rell Surigao'
            },
            {
                'id': 2,
                'title': 'Commercial Building Renovation',
                'description': 'Office space renovation in Mandaue City',
                'image': 'https://images.unsplash.com/photo-1541888946425-d81bb19240f5?w=400',
                'completed_date': '2024-09-20',
                'contractor': 'Kenny Rudge Aro'
            },
            {
                'id': 3,
                'title': 'Road Construction Project',
                'description': 'Highway expansion in Lapu-Lapu City',
                'image': 'https://images.unsplash.com/photo-1504307651254-35680f356dfd?w=400',
                'completed_date': '2024-08-10',
                'contractor': 'Keith Howard Morta'
            }
        ])

    return render_template('home.html',
                           projects=projects,
                           user_name=session.get('name'),
                           user_role=session.get('role'))


@app.route('/jobs', methods=['GET', 'POST'])
def jobs():
    if 'user_id' not in session:
        return redirect(url_for('login'))

    if request.method == 'POST':
        if session.get('role') == 'contractor':
            job_posts.append({
                'id': len(job_posts) + 1,
                'title': request.form.get('title'),
                'description': request.form.get('description'),
                'location': request.form.get('location'),
                'budget': request.form.get('budget'),
                'contractor': session.get('name'),
                'posted_date': datetime.now().strftime('%Y-%m-%d %H:%M'),
                'applications': []
            })
            flash('Job posted successfully!', 'success')

    return render_template('jobs.html',
                           job_posts=job_posts,
                           user_role=session.get('role'),
                           user_name=session.get('name'))


@app.route('/apply/<int:job_id>', methods=['POST'])
def apply_job(job_id):
    if 'user_id' not in session:
        return redirect(url_for('login'))

    comment = request.form.get('comment')

    for job in job_posts:
        if job['id'] == job_id:
            job['applications'].append({
                'worker': session.get('name'),
                'worker_email': session.get('user_id'),
                'comment': comment,
                'date': datetime.now().strftime('%Y-%m-%d %H:%M'),
                'status': 'pending'
            })
            flash('Application submitted!', 'success')
            break

    return redirect(url_for('jobs'))


@app.route('/approve/<int:job_id>/<int:app_index>', methods=['POST'])
def approve_application(job_id, app_index):
    if 'user_id' not in session or session.get('role') != 'contractor':
        return redirect(url_for('jobs'))

    for job in job_posts:
        if job['id'] == job_id and job['contractor'] == session.get('name'):
            if app_index < len(job['applications']):
                job['applications'][app_index]['status'] = 'approved'
                flash('Application approved!', 'success')
            break

    return redirect(url_for('jobs'))


@app.route('/reject/<int:job_id>/<int:app_index>', methods=['POST'])
def reject_application(job_id, app_index):
    if 'user_id' not in session or session.get('role') != 'contractor':
        return redirect(url_for('jobs'))

    for job in job_posts:
        if job['id'] == job_id and job['contractor'] == session.get('name'):
            if app_index < len(job['applications']):
                job['applications'][app_index]['status'] = 'rejected'
                flash('Application rejected!', 'success')
            break

    return redirect(url_for('jobs'))


@app.route('/logout')
def logout():
    session.clear()
    flash('Logged out successfully!', 'success')
    return redirect(url_for('login'))


if __name__ == '__main__':
    app.run(debug=True)