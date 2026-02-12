# Relationships (1:1, 1:N, N:M)

## Overview

Relationships define how entities connect to each other in the database. EF Core supports three types:

| Type                  | Example                            | Database Implementation      |
|-----------------------|------------------------------------|------------------------------|
| One-to-One (1:1)      | User → UserProfile                | FK on dependent table         |
| One-to-Many (1:N)     | Category → Products               | FK on the "many" side         |
| Many-to-Many (N:M)    | Students ↔ Courses                | Join table                    |

---

## One-to-Many (1:N) — Most Common

One parent has many children. The child holds the foreign key.

```
Category (1) ──── (*) Product
   │                    │
   Id                   Id
   Name                 Name
                        Price
                        CategoryId  ← FK
```

### Entity Classes

```csharp
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;

    // Navigation: one category has MANY products
    public ICollection<Product> Products { get; set; } = new List<Product>();
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }

    // Foreign key
    public int CategoryId { get; set; }

    // Navigation: one product belongs to ONE category
    public Category Category { get; set; } = null!;
}
```

### Fluent API Configuration

```csharp
public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.HasOne(p => p.Category)          // Product has ONE Category
            .WithMany(c => c.Products)           // Category has MANY Products
            .HasForeignKey(p => p.CategoryId)    // FK is on Product
            .OnDelete(DeleteBehavior.Restrict);  // Don't cascade delete
    }
}
```

### Usage

```csharp
// Create with relationship
var category = new Category { Name = "Electronics" };
var product = new Product
{
    Name = "Laptop",
    Price = 999.99m,
    Category = category  // EF Core sets CategoryId automatically
};
_context.Products.Add(product);
await _context.SaveChangesAsync();

// Query with includes
var productsWithCategory = await _context.Products
    .Include(p => p.Category)
    .Where(p => p.Category.Name == "Electronics")
    .ToListAsync();

// Query from parent side
var categoryWithProducts = await _context.Categories
    .Include(c => c.Products)
    .FirstOrDefaultAsync(c => c.Id == 1);
```

---

## One-to-One (1:1)

Each entity has exactly one related entity.

```
User (1) ──── (1) UserProfile
  │                  │
  Id                 Id
  Name               Bio
  Email              AvatarUrl
                     UserId  ← FK (unique)
```

### Entity Classes

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;

    // Navigation: one user has ONE profile
    public UserProfile? Profile { get; set; }
}

public class UserProfile
{
    public int Id { get; set; }
    public string? Bio { get; set; }
    public string? AvatarUrl { get; set; }
    public DateTime? DateOfBirth { get; set; }

    // Foreign key (unique)
    public int UserId { get; set; }

    // Navigation: one profile belongs to ONE user
    public User User { get; set; } = null!;
}
```

### Fluent API Configuration

```csharp
public class UserProfileConfiguration : IEntityTypeConfiguration<UserProfile>
{
    public void Configure(EntityTypeBuilder<UserProfile> builder)
    {
        builder.HasOne(p => p.User)              // Profile has ONE User
            .WithOne(u => u.Profile)             // User has ONE Profile
            .HasForeignKey<UserProfile>(p => p.UserId)  // FK on Profile
            .OnDelete(DeleteBehavior.Cascade);   // Delete profile when user is deleted
    }
}
```

### Usage

```csharp
// Create
var user = new User
{
    Name = "Ahmed",
    Email = "ahmed@email.com",
    Profile = new UserProfile
    {
        Bio = "Backend developer",
        AvatarUrl = "/images/ahmed.jpg"
    }
};
_context.Users.Add(user);

// Query
var userWithProfile = await _context.Users
    .Include(u => u.Profile)
    .FirstOrDefaultAsync(u => u.Id == 1);
```

---

## Many-to-Many (N:M)

Each entity can relate to multiple of the other. Requires a **join table**.

```
Student (*) ──── (*) Course
                │
         StudentCourse (join table)
         ├── StudentId  ← FK
         └── CourseId   ← FK
```

### Simple Many-to-Many (EF Core 5+ — Implicit Join Table)

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;

    // Navigation
    public ICollection<Course> Courses { get; set; } = new List<Course>();
}

public class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;

    // Navigation
    public ICollection<Student> Students { get; set; } = new List<Student>();
}
```

EF Core automatically creates a `CourseStudent` join table. Configure it:

```csharp
public class StudentConfiguration : IEntityTypeConfiguration<Student>
{
    public void Configure(EntityTypeBuilder<Student> builder)
    {
        builder.HasMany(s => s.Courses)
            .WithMany(c => c.Students)
            .UsingEntity(j => j.ToTable("StudentCourses"));  // Custom join table name
    }
}
```

### Many-to-Many with Payload (Explicit Join Entity)

When the join table has extra data (enrollment date, grade, etc.):

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public ICollection<Enrollment> Enrollments { get; set; } = new List<Enrollment>();
}

public class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public ICollection<Enrollment> Enrollments { get; set; } = new List<Enrollment>();
}

// Explicit join entity with extra fields
public class Enrollment
{
    public int StudentId { get; set; }
    public Student Student { get; set; } = null!;

    public int CourseId { get; set; }
    public Course Course { get; set; } = null!;

    // Extra payload
    public DateTime EnrolledAt { get; set; } = DateTime.UtcNow;
    public string? Grade { get; set; }
    public bool IsCompleted { get; set; }
}
```

```csharp
public class EnrollmentConfiguration : IEntityTypeConfiguration<Enrollment>
{
    public void Configure(EntityTypeBuilder<Enrollment> builder)
    {
        // Composite primary key
        builder.HasKey(e => new { e.StudentId, e.CourseId });

        builder.HasOne(e => e.Student)
            .WithMany(s => s.Enrollments)
            .HasForeignKey(e => e.StudentId);

        builder.HasOne(e => e.Course)
            .WithMany(c => c.Enrollments)
            .HasForeignKey(e => e.CourseId);
    }
}
```

### Usage

```csharp
// Enroll a student
var enrollment = new Enrollment
{
    StudentId = 1,
    CourseId = 5,
    EnrolledAt = DateTime.UtcNow
};
_context.Enrollments.Add(enrollment);

// Query: students in a course
var students = await _context.Enrollments
    .Where(e => e.CourseId == 5)
    .Include(e => e.Student)
    .Select(e => new { e.Student.Name, e.EnrolledAt, e.Grade })
    .ToListAsync();

// Query: courses for a student
var courses = await _context.Students
    .Where(s => s.Id == 1)
    .SelectMany(s => s.Enrollments)
    .Include(e => e.Course)
    .ToListAsync();
```

---

## Real-World E-Commerce Example

```csharp
public class User : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;

    // 1:1
    public UserProfile? Profile { get; set; }

    // 1:N
    public ICollection<Order> Orders { get; set; } = new List<Order>();
    public ICollection<Review> Reviews { get; set; } = new List<Review>();
}

public class Product : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }

    // 1:N (child side)
    public int CategoryId { get; set; }
    public Category Category { get; set; } = null!;

    // 1:N (parent side)
    public ICollection<Review> Reviews { get; set; } = new List<Review>();
    public ICollection<OrderItem> OrderItems { get; set; } = new List<OrderItem>();

    // N:M
    public ICollection<Tag> Tags { get; set; } = new List<Tag>();
}

public class Order : BaseEntity
{
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }

    // 1:N (child side)
    public int UserId { get; set; }
    public User User { get; set; } = null!;

    // 1:N (parent side)
    public ICollection<OrderItem> Items { get; set; } = new List<OrderItem>();
}
```

---

## Summary

| Relationship | FK Location       | EF Core Config                              |
|-------------|-------------------|---------------------------------------------|
| 1:1          | Dependent table  | `HasOne().WithOne().HasForeignKey<Dep>()`   |
| 1:N          | "Many" side      | `HasOne().WithMany().HasForeignKey()`       |
| N:M (simple) | Auto join table  | `HasMany().WithMany()`                      |
| N:M (payload)| Explicit join    | Two `HasOne().WithMany()` on join entity    |

| Navigation Property              | Represents                     |
|----------------------------------|--------------------------------|
| `public T Entity { get; set; }`  | Single related entity (1 side) |
| `public ICollection<T> Items`    | Multiple related entities (N side) |
