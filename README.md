# Laravel 12 Advanced CRUD Guide - Complete Step-by-Step Implementation
## Student Management System with Senior-Level Patterns

---

## Table of Contents
1. [Project Setup & Installation](#1-project-setup--installation)
2. [Generate Files Using Artisan](#2-generate-files-using-artisan)
3. [Database Design & Migration](#3-database-design--migration)
4. [Architecture Overview](#4-architecture-overview)
5. [Model Setup](#5-model-setup)
6. [Service Layer Implementation](#6-service-layer-implementation)
7. [Repository Pattern](#7-repository-pattern)
8. [Form Requests & Validation](#8-form-requests--validation)
9. [Controller Implementation](#9-controller-implementation)
10. [Routes Configuration](#10-routes-configuration)
11. [Views & Templates](#11-views--templates)
12. [Error Handling](#12-error-handling)
13. [Running & Testing](#13-running--testing)

---

## 1. Project Setup & Installation

### Prerequisites
- PHP 8.2+
- Laravel 12
- MySQL/PostgreSQL
- Composer
- Git (optional)

### Step 1.1: Create New Laravel Project

```bash
# Create new Laravel project
composer create-project laravel/laravel student-cms

# Navigate to project
cd student-cms

# Setup environment file
cp .env.example .env
php artisan key:generate
```

### Step 1.2: Configure Database

**File: `.env`**

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=student_cms
DB_USERNAME=root
DB_PASSWORD=
```

Or use Laravel Sail (Docker):

```bash
# Install Laravel Sail
composer require laravel/sail --dev
php artisan sail:install

# Start services
./vendor/bin/sail up -d

# Run migrations with Sail
./vendor/bin/sail artisan migrate
```

---

## 2. Generate Files Using Artisan

### Step 2.1: Generate Model, Migration, Factory, and Seeder

```bash
php artisan make:model Student -mfs
```

This creates:
- `app/Models/Student.php` - Model class
- `database/migrations/xxxx_xx_xx_create_students_table.php` - Migration
- `database/factories/StudentFactory.php` - Factory (for testing)
- `database/seeders/StudentSeeder.php` - Seeder (for sample data)

### Step 2.2: Generate Controller with Resource Methods

```bash
php artisan make:controller StudentController --resource --model=Student
```

This creates:
- `app/Http/Controllers/StudentController.php` - Controller with CRUD methods

### Step 2.3: Generate Form Request Classes

```bash
# For storing/creating students
php artisan make:request StoreStudentRequest

# For updating students
php artisan make:request UpdateStudentRequest
```

This creates:
- `app/Http/Requests/StoreStudentRequest.php`
- `app/Http/Requests/UpdateStudentRequest.php`

### Step 2.4: Create Directories for Services and Repositories

```bash
# Create Service directory
mkdir -p app/Services

# Create Repository directory
mkdir -p app/Repositories

# Create Filters directory (optional, for advanced filtering)
mkdir -p app/Filters

# Create views directories
mkdir -p resources/views/students
mkdir -p resources/views/layouts
mkdir -p resources/views/errors
```

### Step 2.5: Create Class Files Manually

```bash
# Service class
touch app/Services/StudentService.php

# Repository interface and implementation
touch app/Repositories/StudentRepositoryInterface.php
touch app/Repositories/StudentRepository.php

# Filter class (optional)
touch app/Filters/StudentFilter.php

# View files
touch resources/views/layouts/app.blade.php
touch resources/views/students/index.blade.php
touch resources/views/students/create.blade.php
touch resources/views/students/show.blade.php
touch resources/views/students/edit.blade.php
touch resources/views/errors/404.blade.php
touch resources/views/errors/500.blade.php
```

### Step 2.6: Automated Setup Script (Optional)

Create **`setup-student-crud.sh`** and run it:

```bash
#!/bin/bash

echo "🚀 Setting up Student CRUD System..."

# Generate files
echo "📦 Creating Model and Database files..."
php artisan make:model Student -mfs

echo "🎮 Creating Controller..."
php artisan make:controller StudentController --resource --model=Student

echo "📝 Creating Form Requests..."
php artisan make:request StoreStudentRequest
php artisan make:request UpdateStudentRequest

# Create directories
echo "📁 Creating directories..."
mkdir -p app/Services
mkdir -p app/Repositories
mkdir -p app/Filters
mkdir -p resources/views/students
mkdir -p resources/views/errors

# Create class files
echo "📄 Creating class files..."
touch app/Services/StudentService.php
touch app/Repositories/StudentRepositoryInterface.php
touch app/Repositories/StudentRepository.php
touch app/Filters/StudentFilter.php

# Create view files
echo "🎨 Creating view templates..."
touch resources/views/layouts/app.blade.php
touch resources/views/students/index.blade.php
touch resources/views/students/create.blade.php
touch resources/views/students/show.blade.php
touch resources/views/students/edit.blade.php
touch resources/views/errors/404.blade.php
touch resources/views/errors/500.blade.php

echo "✅ Files created! Now follow the guide to populate each file."
```

**Run it:**
```bash
chmod +x setup-student-crud.sh
./setup-student-crud.sh
```

---

## 3. Database Design & Migration

### Step 3.1: Update the Migration File

After running `php artisan make:model Student -mfs`, open the migration file:

**File: `database/migrations/xxxx_xx_xx_create_students_table.php`**

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('students', function (Blueprint $table) {
            $table->id();
            $table->string('student_id')->unique()->index();
            $table->string('first_name')->index();
            $table->string('last_name')->index();
            $table->string('email')->unique();
            $table->date('date_of_birth');
            $table->date('admission_date')->index();
            $table->string('standard')->index(); // 1st, 2nd, 3rd, etc.
            $table->string('class')->index(); // A, B, C sections
            $table->string('phone')->nullable();
            $table->text('address')->nullable();
            $table->enum('status', ['active', 'inactive', 'graduated'])->default('active')->index();
            $table->timestamps();
            $table->softDeletes(); // For soft delete functionality
            
            // Indexes for common queries
            $table->index(['standard', 'class']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('students');
    }
};
```

### Step 3.2: Run the Migration

```bash
php artisan migrate
```

This creates the `students` table in your database.

---

## 4. Architecture Overview

### Design Pattern: Service + Repository Pattern

```
HTTP Request
   ↓
Form Request (Validation & Sanitization)
   ↓
Controller (HTTP Handler)
   ↓
Service Layer (Business Logic)
   ↓
Repository Layer (Data Access)
   ↓
Model (Eloquent ORM)
   ↓
Database
```

**Why This Pattern?**
- ✅ **Separation of Concerns** - Each layer has one responsibility
- ✅ **Testability** - Easy to unit test each layer
- ✅ **Reusability** - Service logic can be used by multiple controllers
- ✅ **Flexible Data Sources** - Switch database with repository
- ✅ **Cleaner Controllers** - Focus on HTTP, not business logic
- ✅ **Professional Code Structure** - Industry-standard approach

---

## 5. Model Setup

### Step 5.1: Update the Student Model

**File: `app/Models/Student.php`**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Student extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'student_id',
        'first_name',
        'last_name',
        'email',
        'date_of_birth',
        'admission_date',
        'standard',
        'class',
        'phone',
        'address',
        'status',
    ];

    protected $casts = [
        'date_of_birth' => 'date',
        'admission_date' => 'date',
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
    ];

    // ============ Accessors ============
    
    /**
     * Get full name (first + last)
     */
    public function getFullNameAttribute(): string
    {
        return "{$this->first_name} {$this->last_name}";
    }

    /**
     * Calculate age from date of birth
     */
    public function getAgeAttribute(): int
    {
        return $this->date_of_birth->age;
    }

    // ============ Query Scopes (Reusable Filters) ============
    
    /**
     * Filter active students
     */
    public function scopeActive($query)
    {
        return $query->where('status', 'active');
    }

    /**
     * Filter by standard
     */
    public function scopeByStandard($query, string $standard)
    {
        return $query->where('standard', $standard);
    }

    /**
     * Filter by class
     */
    public function scopeByClass($query, string $class)
    {
        return $query->where('class', $class);
    }

    /**
     * Search by name or email
     */
    public function scopeByName($query, string $name)
    {
        return $query->where(function ($q) use ($name) {
            $q->where('first_name', 'like', "%{$name}%")
              ->orWhere('last_name', 'like', "%{$name}%")
              ->orWhere('email', 'like', "%{$name}%");
        });
    }

    /**
     * Search by student ID
     */
    public function scopeByStudentId($query, string $studentId)
    {
        return $query->where('student_id', 'like', "%{$studentId}%");
    }

    /**
     * Sort by name
     */
    public function scopeOrderByName($query, string $direction = 'asc')
    {
        return $query->orderBy('first_name', $direction)
                     ->orderBy('last_name', $direction);
    }

    /**
     * Sort by email
     */
    public function scopeOrderByEmail($query, string $direction = 'asc')
    {
        return $query->orderBy('email', $direction);
    }

    /**
     * Sort by admission date
     */
    public function scopeOrderByAdmissionDate($query, string $direction = 'desc')
    {
        return $query->orderBy('admission_date', $direction);
    }
}
```

---

## 6. Service Layer Implementation

### Step 6.1: Create Student Service

**File: `app/Services/StudentService.php`**

```php
<?php

namespace App\Services;

use App\Models\Student;
use App\Repositories\StudentRepositoryInterface;
use Illuminate\Pagination\Paginator;
use Illuminate\Support\Collection;
use Illuminate\Database\Eloquent\ModelNotFoundException;

class StudentService
{
    public function __construct(
        protected StudentRepositoryInterface $repository
    ) {}

    /**
     * Create a new student with auto-generated student ID
     * 
     * @throws \Exception
     */
    public function createStudent(array $data): Student
    {
        try {
            // Generate unique student ID
            $data['student_id'] = $this->generateStudentId();

            return $this->repository->create($data);
        } catch (\Exception $e) {
            throw new \Exception("Failed to create student: " . $e->getMessage());
        }
    }

    /**
     * Update student (excluding student_id and email)
     * 
     * @throws ModelNotFoundException
     */
    public function updateStudent(int $id, array $data): Student
    {
        $student = $this->repository->findOrFail($id);

        // Prevent updating student_id and email
        unset($data['student_id'], $data['email']);

        try {
            return $this->repository->update($id, $data);
        } catch (\Exception $e) {
            throw new \Exception("Failed to update student: " . $e->getMessage());
        }
    }

    /**
     * Get student by ID with error handling
     * 
     * @throws ModelNotFoundException
     */
    public function getStudent(int $id): Student
    {
        return $this->repository->findOrFail($id);
    }

    /**
     * Get paginated students with filters and sorting
     */
    public function getStudents(array $filters = [], int $perPage = 15): Paginator
    {
        return $this->repository->getFiltered($filters, $perPage);
    }

    /**
     * Soft delete student
     * 
     * @throws ModelNotFoundException
     */
    public function deleteStudent(int $id): bool
    {
        return $this->repository->delete($id);
    }

    /**
     * Restore soft-deleted student
     */
    public function restoreStudent(int $id): bool
    {
        return $this->repository->restore($id);
    }

    /**
     * Permanently delete student
     */
    public function permanentlyDeleteStudent(int $id): bool
    {
        return $this->repository->forceDelete($id);
    }

    /**
     * Generate unique student ID
     * Format: STU-2025-001, STU-2025-002, etc.
     */
    protected function generateStudentId(): string
    {
        $year = now()->year;
        $lastStudent = $this->repository->getLatestStudent();
        
        if (!$lastStudent) {
            return "STU-{$year}-001";
        }

        // Extract number from last student ID
        $lastNumber = (int) substr($lastStudent->student_id, -3);
        $nextNumber = str_pad($lastNumber + 1, 3, '0', STR_PAD_LEFT);

        return "STU-{$year}-{$nextNumber}";
    }

    /**
     * Get all unique standards for dropdown
     */
    public function getStandards(): Collection
    {
        return $this->repository->getDistinct('standard');
    }

    /**
     * Get all unique classes for dropdown
     */
    public function getClasses(): Collection
    {
        return $this->repository->getDistinct('class');
    }
}
```

---

## 7. Repository Pattern

### Step 7.1: Create Repository Interface

**File: `app/Repositories/StudentRepositoryInterface.php`**

```php
<?php

namespace App\Repositories;

use App\Models\Student;
use Illuminate\Pagination\Paginator;
use Illuminate\Support\Collection;

interface StudentRepositoryInterface
{
    public function create(array $data): Student;
    public function update(int $id, array $data): Student;
    public function findOrFail(int $id): Student;
    public function delete(int $id): bool;
    public function restore(int $id): bool;
    public function forceDelete(int $id): bool;
    public function getFiltered(array $filters, int $perPage): Paginator;
    public function getLatestStudent(): ?Student;
    public function getDistinct(string $column): Collection;
}
```

### Step 7.2: Create Repository Implementation

**File: `app/Repositories/StudentRepository.php`**

```php
<?php

namespace App\Repositories;

use App\Models\Student;
use Illuminate\Pagination\Paginator;
use Illuminate\Support\Collection;

class StudentRepository implements StudentRepositoryInterface
{
    public function __construct(
        protected Student $model
    ) {}

    public function create(array $data): Student
    {
        return $this->model->create($data);
    }

    public function update(int $id, array $data): Student
    {
        $student = $this->findOrFail($id);
        $student->update($data);
        return $student->fresh();
    }

    public function findOrFail(int $id): Student
    {
        return $this->model->findOrFail($id);
    }

    public function delete(int $id): bool
    {
        $student = $this->findOrFail($id);
        return $student->delete();
    }

    public function restore(int $id): bool
    {
        $student = $this->model->withTrashed()->findOrFail($id);
        return $student->restore();
    }

    public function forceDelete(int $id): bool
    {
        $student = $this->model->withTrashed()->findOrFail($id);
        return (bool) $student->forceDelete();
    }

    /**
     * Get filtered, sorted, and paginated students
     */
    public function getFiltered(array $filters, int $perPage = 15): Paginator
    {
        $query = $this->model->query();

        // Text search (name, email, student ID)
        if (!empty($filters['search'])) {
            $query->where(function ($q) use ($filters) {
                $q->byName($filters['search'])
                  ->orWhere(function ($q2) use ($filters) {
                      $q2->byStudentId($filters['search']);
                  });
            });
        }

        // Filter by standard (multi-select)
        if (!empty($filters['standard'])) {
            $standards = is_array($filters['standard']) 
                ? $filters['standard'] 
                : [$filters['standard']];
            $query->whereIn('standard', $standards);
        }

        // Filter by class (multi-select)
        if (!empty($filters['class'])) {
            $classes = is_array($filters['class']) 
                ? $filters['class'] 
                : [$filters['class']];
            $query->whereIn('class', $classes);
        }

        // Filter by status
        if (!empty($filters['status'])) {
            $query->where('status', $filters['status']);
        }

        // Sorting
        $sortBy = $filters['sort_by'] ?? 'admission_date';
        $sortDirection = $filters['sort_direction'] ?? 'desc';

        switch ($sortBy) {
            case 'name':
                $query->orderByName($sortDirection);
                break;
            case 'email':
                $query->orderByEmail($sortDirection);
                break;
            case 'admission_date':
            default:
                $query->orderByAdmissionDate($sortDirection);
                break;
        }

        return $query->paginate($perPage)
                     ->withQueryString(); // Persist filters in pagination links
    }

    public function getLatestStudent(): ?Student
    {
        return $this->model->latest('id')->first();
    }

    public function getDistinct(string $column): Collection
    {
        return $this->model->distinct()
                          ->pluck($column)
                          ->sort()
                          ->values();
    }
}
```

### Step 7.3: Register Repository in Service Container

**File: `app/Providers/AppServiceProvider.php`**

Update the `register()` method:

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use App\Repositories\StudentRepository;
use App\Repositories\StudentRepositoryInterface;

class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        // Bind the interface to the implementation
        $this->app->bind(
            StudentRepositoryInterface::class,
            StudentRepository::class
        );
    }

    public function boot(): void
    {
        //
    }
}
```

---

## 8. Form Requests & Validation

### Step 8.1: Create Store Student Request

**File: `app/Http/Requests/StoreStudentRequest.php`**

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreStudentRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'first_name' => 'required|string|max:50|regex:/^[a-zA-Z\s]+$/',
            'last_name' => 'required|string|max:50|regex:/^[a-zA-Z\s]+$/',
            'email' => 'required|email|unique:students,email|max:100',
            'date_of_birth' => 'required|date|before:today|after:1990-01-01',
            'admission_date' => 'required|date|after_or_equal:today|before_or_equal:' . now()->addDays(365)->toDateString(),
            'standard' => 'required|string|in:1st,2nd,3rd,4th,5th,6th,7th,8th,9th,10th,11th,12th',
            'class' => 'required|string|in:A,B,C,D,E',
            'phone' => 'nullable|regex:/^[0-9\-\+\(\)\s]{10,15}$/',
            'address' => 'nullable|string|max:255',
        ];
    }

    public function messages(): array
    {
        return [
            'first_name.required' => 'First name is required.',
            'first_name.regex' => 'First name can only contain letters and spaces.',
            'email.unique' => 'This email is already registered.',
            'date_of_birth.before' => 'Date of birth must be in the past.',
            'admission_date.after_or_equal' => 'Admission date must be today or later.',
            'standard.in' => 'Invalid standard selected.',
            'class.in' => 'Invalid class selected.',
            'phone.regex' => 'Phone number format is invalid.',
        ];
    }

    public function validated($key = null, $default = null)
    {
        $data = parent::validated($key, $default);

        if (!is_array($data)) {
            return $data;
        }

        // Sanitize input
        $data['first_name'] = trim($data['first_name']);
        $data['last_name'] = trim($data['last_name']);
        $data['email'] = strtolower(trim($data['email']));

        return $data;
    }
}
```

### Step 8.2: Create Update Student Request

**File: `app/Http/Requests/UpdateStudentRequest.php`**

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class UpdateStudentRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'first_name' => 'required|string|max:50|regex:/^[a-zA-Z\s]+$/',
            'last_name' => 'required|string|max:50|regex:/^[a-zA-Z\s]+$/',
            'date_of_birth' => 'required|date|before:today|after:1990-01-01',
            'admission_date' => 'required|date|before_or_equal:today',
            'standard' => 'required|string|in:1st,2nd,3rd,4th,5th,6th,7th,8th,9th,10th,11th,12th',
            'class' => 'required|string|in:A,B,C,D,E',
            'phone' => 'nullable|regex:/^[0-9\-\+\(\)\s]{10,15}$/',
            'address' => 'nullable|string|max:255',
            'status' => 'nullable|string|in:active,inactive,graduated',
        ];
    }

    public function messages(): array
    {
        return [
            'first_name.required' => 'First name is required.',
            'first_name.regex' => 'First name can only contain letters and spaces.',
            'date_of_birth.before' => 'Date of birth must be in the past.',
            'standard.in' => 'Invalid standard selected.',
            'class.in' => 'Invalid class selected.',
        ];
    }

    public function validated($key = null, $default = null)
    {
        $data = parent::validated($key, $default);

        if (!is_array($data)) {
            return $data;
        }

        $data['first_name'] = trim($data['first_name']);
        $data['last_name'] = trim($data['last_name']);

        return $data;
    }
}
```

---

## 9. Controller Implementation

### Step 9.1: Update StudentController

**File: `app/Http/Controllers/StudentController.php`**

Replace the entire file with:

```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\StoreStudentRequest;
use App\Http\Requests\UpdateStudentRequest;
use App\Services\StudentService;
use Illuminate\View\View;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class StudentController extends Controller
{
    public function __construct(
        protected StudentService $studentService
    ) {}

    /**
     * Display list of students with filters and sorting
     */
    public function index(Request $request): View
    {
        try {
            $filters = [
                'search' => $request->input('search'),
                'standard' => $request->input('standard'),
                'class' => $request->input('class'),
                'status' => $request->input('status'),
                'sort_by' => $request->input('sort_by', 'admission_date'),
                'sort_direction' => $request->input('sort_direction', 'desc'),
            ];

            $students = $this->studentService->getStudents($filters, 15);
            $standards = $this->studentService->getStandards();
            $classes = $this->studentService->getClasses();

            return view('students.index', compact('students', 'standards', 'classes'));
        } catch (\Exception $e) {
            return back()->withError("Error loading students: " . $e->getMessage());
        }
    }

    /**
     * Show create student form
     */
    public function create(): View
    {
        try {
            $standards = $this->studentService->getStandards();
            $classes = $this->studentService->getClasses();

            return view('students.create', compact('standards', 'classes'));
        } catch (\Exception $e) {
            return back()->withError("Error loading form: " . $e->getMessage());
        }
    }

    /**
     * Store new student in database
     */
    public function store(StoreStudentRequest $request): RedirectResponse
    {
        try {
            $student = $this->studentService->createStudent($request->validated());

            return redirect()->route('students.show', $student)
                           ->with('success', "Student {$student->full_name} created successfully!");
        } catch (\Exception $e) {
            return back()->withError("Failed to create student: " . $e->getMessage())
                        ->withInput();
        }
    }

    /**
     * Display specific student details
     */
    public function show(int $id): View
    {
        try {
            $student = $this->studentService->getStudent($id);
            return view('students.show', compact('student'));
        } catch (\Illuminate\Database\Eloquent\ModelNotFoundException $e) {
            return back()->withError("Student not found.");
        } catch (\Exception $e) {
            return back()->withError("Error loading student: " . $e->getMessage());
        }
    }

    /**
     * Show edit form for student
     */
    public function edit(int $id): View
    {
        try {
            $student = $this->studentService->getStudent($id);
            $standards = $this->studentService->getStandards();
            $classes = $this->studentService->getClasses();

            return view('students.edit', compact('student', 'standards', 'classes'));
        } catch (\Illuminate\Database\Eloquent\ModelNotFoundException $e) {
            return back()->withError("Student not found.");
        } catch (\Exception $e) {
            return back()->withError("Error loading student: " . $e->getMessage());
        }
    }

    /**
     * Update student in database
     */
    public function update(UpdateStudentRequest $request, int $id): RedirectResponse
    {
        try {
            $student = $this->studentService->updateStudent($id, $request->validated());

            return redirect()->route('students.show', $student)
                           ->with('success', "Student {$student->full_name} updated successfully!");
        } catch (\Illuminate\Database\Eloquent\ModelNotFoundException $e) {
            return back()->withError("Student not found.");
        } catch (\Exception $e) {
            return back()->withError("Failed to update student: " . $e->getMessage())
                        ->withInput();
        }
    }

    /**
     * Soft delete student
     */
    public function destroy(int $id): RedirectResponse
    {
        try {
            $student = $this->studentService->getStudent($id);
            $name = $student->full_name;

            $this->studentService->deleteStudent($id);

            return redirect()->route('students.index')
                           ->with('success', "Student {$name} deleted successfully!");
        } catch (\Illuminate\Database\Eloquent\ModelNotFoundException $e) {
            return back()->withError("Student not found.");
        } catch (\Exception $e) {
            return back()->withError("Failed to delete student: " . $e->getMessage());
        }
    }
}
```

---

## 10. Routes Configuration

### Step 10.1: Update Routes

**File: `routes/web.php`**

```php
<?php

use App\Http\Controllers\StudentController;
use Illuminate\Support\Facades\Route;

// Redirect root to students
Route::redirect('/', '/students');

// Student CRUD routes (creates 7 routes automatically)
// GET     /students              - index
// GET     /students/create       - create
// POST    /students              - store
// GET     /students/{id}         - show
// GET     /students/{id}/edit    - edit
// PUT     /students/{id}         - update
// DELETE  /students/{id}         - destroy
Route::resource('students', StudentController::class);

// Additional routes for admin (optional)
Route::prefix('admin')->middleware('auth')->group(function () {
    Route::delete('/students/{student}/force', [StudentController::class, 'forceDelete'])
         ->name('students.forceDelete');
    Route::post('/students/{student}/restore', [StudentController::class, 'restore'])
         ->name('students.restore');
});
```

---

## 11. Views & Templates

### Step 11.1: Create Base Layout

**File: `resources/views/layouts/app.blade.php`**

```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title', 'Student Management System')</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background-color: #f8f9fa; }
        .navbar { box-shadow: 0 2px 4px rgba(0,0,0,.1); }
        .card { border-radius: 8px; border: none; box-shadow: 0 2px 8px rgba(0,0,0,.08); }
        .btn-primary { background-color: #0d6efd; }
        .table-hover tbody tr:hover { background-color: #f5f5f5; }
    </style>
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-light bg-white">
        <div class="container-lg">
            <a class="navbar-brand fw-bold" href="{{ route('students.index') }}">
                📚 Student CMS
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="{{ route('students.index') }}">Students</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link btn btn-primary text-white ms-2" href="{{ route('students.create') }}">
                            ➕ New Student
                        </a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <div class="container-lg py-4">
        <!-- Alert Messages -->
        @if ($errors->any())
            <div class="alert alert-danger alert-dismissible fade show" role="alert">
                <strong>Validation Error!</strong>
                <ul class="mb-0">
                    @foreach ($errors->all() as $error)
                        <li>{{ $error }}</li>
                    @endforeach
                </ul>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        @if (session('success'))
            <div class="alert alert-success alert-dismissible fade show" role="alert">
                {{ session('success') }}
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        @if (session('error'))
            <div class="alert alert-danger alert-dismissible fade show" role="alert">
                {{ session('error') }}
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        @endif

        @yield('content')
    </div>

    <footer class="bg-light py-4 mt-5 text-center text-muted">
        <p class="mb-0">&copy; 2025 Student Management System. Built with Laravel 12.</p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    @yield('scripts')
</body>
</html>
```

### Step 11.2: Create List Students View

**File: `resources/views/students/index.blade.php`**

```blade
@extends('layouts.app')

@section('title', 'Students List')

@section('content')
<div class="row mb-4">
    <div class="col-md-8">
        <h1 class="h2">Students Management</h1>
    </div>
    <div class="col-md-4 text-end">
        <a href="{{ route('students.create') }}" class="btn btn-primary">
            ➕ Add New Student
        </a>
    </div>
</div>

<!-- Filters Card -->
<div class="card mb-4">
    <div class="card-body">
        <form method="GET" action="{{ route('students.index') }}" class="row g-3">
            <!-- Search -->
            <div class="col-md-4">
                <input type="text" class="form-control" name="search" 
                       placeholder="Search by name, email, or ID" 
                       value="{{ request('search') }}">
            </div>

            <!-- Standard Filter -->
            <div class="col-md-2">
                <select class="form-select" name="standard[]" multiple>
                    <option value="">-- Standard --</option>
                    @foreach($standards as $standard)
                        <option value="{{ $standard }}" 
                                @selected(in_array($standard, (array)request('standard', [])))>
                            {{ $standard }}
                        </option>
                    @endforeach
                </select>
            </div>

            <!-- Class Filter -->
            <div class="col-md-2">
                <select class="form-select" name="class[]" multiple>
                    <option value="">-- Class --</option>
                    @foreach($classes as $class)
                        <option value="{{ $class }}" 
                                @selected(in_array($class, (array)request('class', [])))>
                            {{ $class }}
                        </option>
                    @endforeach
                </select>
            </div>

            <!-- Sort By -->
            <div class="col-md-2">
                <select class="form-select" name="sort_by">
                    <option value="admission_date" @selected(request('sort_by') == 'admission_date')>
                        Admission Date
                    </option>
                    <option value="name" @selected(request('sort_by') == 'name')>
                        Name
                    </option>
                    <option value="email" @selected(request('sort_by') == 'email')>
                        Email
                    </option>
                </select>
            </div>

            <!-- Sort Direction -->
            <div class="col-md-2">
                <select class="form-select" name="sort_direction">
                    <option value="desc" @selected(request('sort_direction') == 'desc')>
                        Newest First
                    </option>
                    <option value="asc" @selected(request('sort_direction') == 'asc')>
                        Oldest First
                    </option>
                </select>
            </div>

            <!-- Buttons -->
            <div class="col-12">
                <button type="submit" class="btn btn-primary btn-sm">🔍 Search</button>
                <a href="{{ route('students.index') }}" class="btn btn-secondary btn-sm">↻ Reset</a>
            </div>
        </form>
    </div>
</div>

<!-- Students Table -->
<div class="card">
    <div class="table-responsive">
        <table class="table table-hover mb-0">
            <thead class="table-light">
                <tr>
                    <th>Student ID</th>
                    <th>Name</th>
                    <th>Email</th>
                    <th>Standard</th>
                    <th>Class</th>
                    <th>Admission Date</th>
                    <th>Status</th>
                    <th>Actions</th>
                </tr>
            </thead>
            <tbody>
                @forelse($students as $student)
                    <tr>
                        <td>
                            <span class="badge bg-info">{{ $student->student_id }}</span>
                        </td>
                        <td class="fw-500">{{ $student->full_name }}</td>
                        <td>{{ $student->email }}</td>
                        <td>{{ $student->standard }}</td>
                        <td>{{ $student->class }}</td>
                        <td>{{ $student->admission_date->format('M d, Y') }}</td>
                        <td>
                            <span class="badge bg-{{ $student->status === 'active' ? 'success' : 'warning' }}">
                                {{ ucfirst($student->status) }}
                            </span>
                        </td>
                        <td>
                            <a href="{{ route('students.show', $student) }}" 
                               class="btn btn-sm btn-info text-white" title="View">
                                👁️
                            </a>
                            <a href="{{ route('students.edit', $student) }}" 
                               class="btn btn-sm btn-warning" title="Edit">
                                ✏️
                            </a>
                            <form action="{{ route('students.destroy', $student) }}" 
                                  method="POST" class="d-inline">
                                @csrf
                                @method('DELETE')
                                <button type="submit" class="btn btn-sm btn-danger" 
                                        onclick="return confirm('Delete this student?')" 
                                        title="Delete">
                                    🗑️
                                </button>
                            </form>
                        </td>
                    </tr>
                @empty
                    <tr>
                        <td colspan="8" class="text-center py-4 text-muted">
                            No students found. <a href="{{ route('students.create') }}">Create one now!</a>
                        </td>
                    </tr>
                @endforelse
            </tbody>
        </table>
    </div>

    @if($students->count() > 0)
        <div class="card-footer bg-light">
            <div class="d-flex justify-content-between align-items-center">
                <small class="text-muted">
                    Showing {{ $students->firstItem() }} to {{ $students->lastItem() }} 
                    of {{ $students->total() }} students
                </small>
                {{ $students->links() }}
            </div>
        </div>
    @endif
</div>
@endsection
```

### Step 11.3: Create Student Form (Reusable)

**File: `resources/views/students/create.blade.php`**

```blade
@extends('layouts.app')

@section('title', 'Create Student')

@section('content')
<div class="row">
    <div class="col-md-8 offset-md-2">
        <div class="card">
            <div class="card-header bg-primary text-white">
                <h5 class="mb-0">Create New Student</h5>
            </div>
            <div class="card-body">
                <form action="{{ route('students.store') }}" method="POST">
                    @csrf

                    <!-- First Name -->
                    <div class="mb-3 row">
                        <label for="first_name" class="col-md-3 col-form-label">First Name *</label>
                        <div class="col-md-9">
                            <input type="text" class="form-control @error('first_name') is-invalid @enderror" 
                                   id="first_name" name="first_name" value="{{ old('first_name') }}" required>
                            @error('first_name')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Last Name -->
                    <div class="mb-3 row">
                        <label for="last_name" class="col-md-3 col-form-label">Last Name *</label>
                        <div class="col-md-9">
                            <input type="text" class="form-control @error('last_name') is-invalid @enderror" 
                                   id="last_name" name="last_name" value="{{ old('last_name') }}" required>
                            @error('last_name')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Email -->
                    <div class="mb-3 row">
                        <label for="email" class="col-md-3 col-form-label">Email *</label>
                        <div class="col-md-9">
                            <input type="email" class="form-control @error('email') is-invalid @enderror" 
                                   id="email" name="email" value="{{ old('email') }}" required>
                            @error('email')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Date of Birth -->
                    <div class="mb-3 row">
                        <label for="date_of_birth" class="col-md-3 col-form-label">Date of Birth *</label>
                        <div class="col-md-9">
                            <input type="date" class="form-control @error('date_of_birth') is-invalid @enderror" 
                                   id="date_of_birth" name="date_of_birth" value="{{ old('date_of_birth') }}" required>
                            @error('date_of_birth')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Admission Date -->
                    <div class="mb-3 row">
                        <label for="admission_date" class="col-md-3 col-form-label">Admission Date *</label>
                        <div class="col-md-9">
                            <input type="date" class="form-control @error('admission_date') is-invalid @enderror" 
                                   id="admission_date" name="admission_date" value="{{ old('admission_date') }}" required>
                            @error('admission_date')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Standard -->
                    <div class="mb-3 row">
                        <label for="standard" class="col-md-3 col-form-label">Standard *</label>
                        <div class="col-md-9">
                            <select class="form-select @error('standard') is-invalid @enderror" 
                                    id="standard" name="standard" required>
                                <option value="">-- Select Standard --</option>
                                @foreach($standards as $standard)
                                    <option value="{{ $standard }}" @selected(old('standard') == $standard)>
                                        {{ $standard }}
                                    </option>
                                @endforeach
                            </select>
                            @error('standard')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Class -->
                    <div class="mb-3 row">
                        <label for="class" class="col-md-3 col-form-label">Class *</label>
                        <div class="col-md-9">
                            <select class="form-select @error('class') is-invalid @enderror" 
                                    id="class" name="class" required>
                                <option value="">-- Select Class --</option>
                                @foreach($classes as $class)
                                    <option value="{{ $class }}" @selected(old('class') == $class)>
                                        {{ $class }}
                                    </option>
                                @endforeach
                            </select>
                            @error('class')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Phone -->
                    <div class="mb-3 row">
                        <label for="phone" class="col-md-3 col-form-label">Phone</label>
                        <div class="col-md-9">
                            <input type="tel" class="form-control @error('phone') is-invalid @enderror" 
                                   id="phone" name="phone" value="{{ old('phone') }}">
                            @error('phone')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Address -->
                    <div class="mb-3 row">
                        <label for="address" class="col-md-3 col-form-label">Address</label>
                        <div class="col-md-9">
                            <textarea class="form-control @error('address') is-invalid @enderror" 
                                      id="address" name="address" rows="3">{{ old('address') }}</textarea>
                            @error('address')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Buttons -->
                    <div class="mb-3 row">
                        <div class="col-md-9 offset-md-3">
                            <button type="submit" class="btn btn-primary">➕ Create Student</button>
                            <a href="{{ route('students.index') }}" class="btn btn-secondary">← Cancel</a>
                        </div>
                    </div>
                </form>
            </div>
        </div>
    </div>
</div>
@endsection
```

### Step 11.4: Show Student View

**File: `resources/views/students/show.blade.php`**

```blade
@extends('layouts.app')

@section('title', $student->full_name)

@section('content')
<div class="row">
    <div class="col-md-8 offset-md-2">
        <div class="card">
            <div class="card-header bg-info text-white d-flex justify-content-between align-items-center">
                <h5 class="mb-0">Student Details</h5>
                <div>
                    <a href="{{ route('students.edit', $student) }}" class="btn btn-sm btn-warning">✏️ Edit</a>
                    <form action="{{ route('students.destroy', $student) }}" method="POST" class="d-inline">
                        @csrf
                        @method('DELETE')
                        <button type="submit" class="btn btn-sm btn-danger" 
                                onclick="return confirm('Delete this student?')">🗑️ Delete</button>
                    </form>
                </div>
            </div>
            <div class="card-body">
                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Student ID:</label>
                    <div class="col-md-9">
                        <span class="badge bg-info">{{ $student->student_id }}</span>
                    </div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Full Name:</label>
                    <div class="col-md-9">{{ $student->full_name }}</div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Email:</label>
                    <div class="col-md-9">
                        <a href="mailto:{{ $student->email }}">{{ $student->email }}</a>
                    </div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Date of Birth:</label>
                    <div class="col-md-9">
                        {{ $student->date_of_birth->format('M d, Y') }} 
                        <small class="text-muted">(Age: {{ $student->age }})</small>
                    </div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Admission Date:</label>
                    <div class="col-md-9">{{ $student->admission_date->format('M d, Y') }}</div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Standard:</label>
                    <div class="col-md-9">{{ $student->standard }}</div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Class:</label>
                    <div class="col-md-9">{{ $student->class }}</div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Phone:</label>
                    <div class="col-md-9">{{ $student->phone ?? 'N/A' }}</div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Address:</label>
                    <div class="col-md-9">{{ $student->address ?? 'N/A' }}</div>
                </div>

                <div class="row mb-3">
                    <label class="col-md-3 fw-bold">Status:</label>
                    <div class="col-md-9">
                        <span class="badge bg-{{ $student->status === 'active' ? 'success' : 'warning' }}">
                            {{ ucfirst($student->status) }}
                        </span>
                    </div>
                </div>

                <hr>

                <div class="row text-muted small">
                    <label class="col-md-3">Created:</label>
                    <div class="col-md-9">{{ $student->created_at->format('M d, Y h:i A') }}</div>
                </div>

                <div class="row text-muted small">
                    <label class="col-md-3">Last Updated:</label>
                    <div class="col-md-9">{{ $student->updated_at->format('M d, Y h:i A') }}</div>
                </div>
            </div>
            <div class="card-footer">
                <a href="{{ route('students.index') }}" class="btn btn-secondary">← Back to Students</a>
            </div>
        </div>
    </div>
</div>
@endsection
```

### Step 11.5: Edit Student View

**File: `resources/views/students/edit.blade.php`**

```blade
@extends('layouts.app')

@section('title', 'Edit ' . $student->full_name)

@section('content')
<div class="row">
    <div class="col-md-8 offset-md-2">
        <div class="card">
            <div class="card-header bg-warning">
                <h5 class="mb-0">Edit Student</h5>
            </div>
            <div class="card-body">
                <form action="{{ route('students.update', $student) }}" method="POST">
                    @csrf
                    @method('PUT')

                    <!-- Student ID (Read-only) -->
                    <div class="mb-3 row">
                        <label class="col-md-3 col-form-label">Student ID</label>
                        <div class="col-md-9">
                            <input type="text" class="form-control-plaintext fw-bold" 
                                   value="{{ $student->student_id }}" disabled>
                            <small class="text-muted d-block">Cannot be changed</small>
                        </div>
                    </div>

                    <!-- First Name -->
                    <div class="mb-3 row">
                        <label for="first_name" class="col-md-3 col-form-label">First Name *</label>
                        <div class="col-md-9">
                            <input type="text" class="form-control @error('first_name') is-invalid @enderror" 
                                   id="first_name" name="first_name" value="{{ old('first_name', $student->first_name) }}" required>
                            @error('first_name')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Last Name -->
                    <div class="mb-3 row">
                        <label for="last_name" class="col-md-3 col-form-label">Last Name *</label>
                        <div class="col-md-9">
                            <input type="text" class="form-control @error('last_name') is-invalid @enderror" 
                                   id="last_name" name="last_name" value="{{ old('last_name', $student->last_name) }}" required>
                            @error('last_name')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Email (Read-only) -->
                    <div class="mb-3 row">
                        <label class="col-md-3 col-form-label">Email</label>
                        <div class="col-md-9">
                            <input type="email" class="form-control-plaintext" 
                                   value="{{ $student->email }}" disabled>
                            <small class="text-muted d-block">Cannot be changed</small>
                        </div>
                    </div>

                    <!-- Date of Birth -->
                    <div class="mb-3 row">
                        <label for="date_of_birth" class="col-md-3 col-form-label">Date of Birth *</label>
                        <div class="col-md-9">
                            <input type="date" class="form-control @error('date_of_birth') is-invalid @enderror" 
                                   id="date_of_birth" name="date_of_birth" value="{{ old('date_of_birth', $student->date_of_birth->format('Y-m-d')) }}" required>
                            @error('date_of_birth')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Admission Date -->
                    <div class="mb-3 row">
                        <label for="admission_date" class="col-md-3 col-form-label">Admission Date *</label>
                        <div class="col-md-9">
                            <input type="date" class="form-control @error('admission_date') is-invalid @enderror" 
                                   id="admission_date" name="admission_date" value="{{ old('admission_date', $student->admission_date->format('Y-m-d')) }}" required>
                            @error('admission_date')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Standard -->
                    <div class="mb-3 row">
                        <label for="standard" class="col-md-3 col-form-label">Standard *</label>
                        <div class="col-md-9">
                            <select class="form-select @error('standard') is-invalid @enderror" 
                                    id="standard" name="standard" required>
                                <option value="">-- Select Standard --</option>
                                @foreach($standards as $standard)
                                    <option value="{{ $standard }}" @selected(old('standard', $student->standard) == $standard)>
                                        {{ $standard }}
                                    </option>
                                @endforeach
                            </select>
                            @error('standard')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Class -->
                    <div class="mb-3 row">
                        <label for="class" class="col-md-3 col-form-label">Class *</label>
                        <div class="col-md-9">
                            <select class="form-select @error('class') is-invalid @enderror" 
                                    id="class" name="class" required>
                                <option value="">-- Select Class --</option>
                                @foreach($classes as $class)
                                    <option value="{{ $class }}" @selected(old('class', $student->class) == $class)>
                                        {{ $class }}
                                    </option>
                                @endforeach
                            </select>
                            @error('class')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Status -->
                    <div class="mb-3 row">
                        <label for="status" class="col-md-3 col-form-label">Status *</label>
                        <div class="col-md-9">
                            <select class="form-select @error('status') is-invalid @enderror" 
                                    id="status" name="status">
                                <option value="active" @selected(old('status', $student->status) == 'active')>Active</option>
                                <option value="inactive" @selected(old('status', $student->status) == 'inactive')>Inactive</option>
                                <option value="graduated" @selected(old('status', $student->status) == 'graduated')>Graduated</option>
                            </select>
                            @error('status')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Phone -->
                    <div class="mb-3 row">
                        <label for="phone" class="col-md-3 col-form-label">Phone</label>
                        <div class="col-md-9">
                            <input type="tel" class="form-control @error('phone') is-invalid @enderror" 
                                   id="phone" name="phone" value="{{ old('phone', $student->phone) }}">
                            @error('phone')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Address -->
                    <div class="mb-3 row">
                        <label for="address" class="col-md-3 col-form-label">Address</label>
                        <div class="col-md-9">
                            <textarea class="form-control @error('address') is-invalid @enderror" 
                                      id="address" name="address" rows="3">{{ old('address', $student->address) }}</textarea>
                            @error('address')
                                <div class="invalid-feedback">{{ $message }}</div>
                            @enderror
                        </div>
                    </div>

                    <!-- Buttons -->
                    <div class="mb-3 row">
                        <div class="col-md-9 offset-md-3">
                            <button type="submit" class="btn btn-warning">💾 Update Student</button>
                            <a href="{{ route('students.show', $student) }}" class="btn btn-secondary">← Cancel</a>
                        </div>
                    </div>
                </form>
            </div>
        </div>
    </div>
</div>
@endsection
```

### Step 11.6: Error Pages

**File: `resources/views/errors/404.blade.php`**

```blade
@extends('layouts.app')

@section('title', 'Not Found')

@section('content')
<div class="text-center py-5">
    <h1 class="display-1">404</h1>
    <h2 class="h3 mb-4">Student Not Found</h2>
    <p class="text-muted mb-4">The student you're looking for doesn't exist or has been deleted.</p>
    <a href="{{ route('students.index') }}" class="btn btn-primary">← Back to Students</a>
</div>
@endsection
```

**File: `resources/views/errors/500.blade.php`**

```blade
@extends('layouts.app')

@section('title', 'Server Error')

@section('content')
<div class="text-center py-5">
    <h1 class="display-1">500</h1>
    <h2 class="h3 mb-4">Server Error</h2>
    <p class="text-muted mb-4">Something went wrong on our end. Please try again later.</p>
    <a href="{{ route('students.index') }}" class="btn btn-primary">← Back to Students</a>
</div>
@endsection
```

---

## 12. Error Handling

### Step 12.1: Update Exception Handler

**File: `app/Exceptions/Handler.php`**

Update the `register()` method:

```php
<?php

namespace App\Exceptions;

use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Validation\ValidationException;
use Throwable;

class Handler extends ExceptionHandler
{
    protected $dontFlash = [
        'current_password',
        'password',
        'password_confirmation',
    ];

    public function register(): void
    {
        $this->reportable(function (Throwable $e) {
            // Log exceptions
        });

        // Handle ModelNotFoundException (404)
        $this->renderable(function (ModelNotFoundException $e, $request) {
            return response()->view('errors.404', [], 404);
        });

        // Handle ValidationException (422)
        $this->renderable(function (ValidationException $e, $request) {
            if ($request->expectsJson()) {
                return response()->json([
                    'message' => 'Validation failed',
                    'errors' => $e->errors(),
                ], 422);
            }
        });

        // Handle generic exceptions (500)
        $this->renderable(function (Throwable $e, $request) {
            if (app()->environment('production')) {
                return response()->view('errors.500', [], 500);
            }
        });
    }
}
```

---

## 13. Running & Testing

### Step 13.1: Run Migrations

```bash
# Create students table in database
php artisan migrate
```

### Step 13.2: Start Development Server

```bash
# Start Laravel development server
php artisan serve

# Server runs on: http://127.0.0.1:8000
```

### Step 13.3: Test the Application

Open your browser and visit:
```
http://127.0.0.1:8000/students
```

### Step 13.4: Create Sample Data (Optional)

Use Laravel Tinker to create test data:

```bash
# Open Tinker interactive shell
php artisan tinker

# Create 20 students with fake data
>>> App\Models\Student::factory(20)->create();
>>> exit
```

### Step 13.5: Test All Features

1. **Create**: Click "➕ New Student" → Fill form → Submit
2. **Read**: View students list with filters
3. **Update**: Click "✏️ Edit" → Modify data → Save
4. **Delete**: Click "🗑️ Delete" → Confirm (soft delete)
5. **Filters**: Search by name/ID, filter by standard/class, sort results
6. **Pagination**: Navigate through pages

---

## Complete File Structure

After finishing all steps, your project structure should look like:

```
student-cms/
├── app/
│   ├── Exceptions/
│   │   └── Handler.php (updated)
│   ├── Filters/
│   │   └── StudentFilter.php (optional)
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── StudentController.php (updated)
│   │   ├── Requests/
│   │   │   ├── StoreStudentRequest.php
│   │   │   └── UpdateStudentRequest.php
│   ├── Models/
│   │   └── Student.php (updated)
│   ├── Repositories/
│   │   ├── StudentRepositoryInterface.php
│   │   └── StudentRepository.php
│   ├── Services/
│   │   └── StudentService.php
│   └── Providers/
│       └── AppServiceProvider.php (updated)
├── database/
│   ├── migrations/
│   │   └── xxxx_xx_xx_create_students_table.php (updated)
│   ├── factories/
│   │   └── StudentFactory.php
│   └── seeders/
│       └── StudentSeeder.php
├── resources/
│   └── views/
│       ├── layouts/
│       │   └── app.blade.php
│       ├── students/
│       │   ├── index.blade.php
│       │   ├── create.blade.php
│       │   ├── show.blade.php
│       │   └── edit.blade.php
│       └── errors/
│           ├── 404.blade.php
│           └── 500.blade.php
├── routes/
│   └── web.php (updated)
├── .env (configured)
├── composer.json
└── setup-student-crud.sh (optional automated setup)
```

---

## Key Features Implemented

✅ **Service + Repository Pattern** - Clean, testable architecture
✅ **Form Request Validation** - Centralized validation rules
✅ **Model Scopes** - Reusable database queries
✅ **Advanced Filtering** - Search, multi-select filters, sorting
✅ **Pagination** - Persistent query strings across pages
✅ **Soft Deletes** - Safe data removal with recovery
✅ **Auto-Generated IDs** - Sequential student ID generation
✅ **Error Handling** - Proper exception management
✅ **Security** - CSRF, SQL injection, XSS protection
✅ **Bootstrap UI** - Professional, responsive interface

---

## Helpful Commands Reference

```bash
# List all routes
php artisan route:list

# Clear caches
php artisan cache:clear
php artisan config:clear
php artisan view:clear

# Database commands
php artisan migrate:status
php artisan migrate:rollback
php artisan migrate:fresh --seed

# Interactive shell
php artisan tinker
```

---

**🎉 You're done! Your production-ready Student CRUD system is ready to use.**

**Created: December 2025 | Laravel 12 | Complete Implementation**
