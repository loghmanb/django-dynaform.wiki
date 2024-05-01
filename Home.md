# [django-dynaform](https://pypi.org/project/django-dynaform/) ![PyPI](https://img.shields.io/pypi/v/django-dynaform?label=django-dynaform)

## Introduction
In Django web development, managing dynamic database table definitions can be a challenging task, especially when it comes to ensuring consistency and versioning. One innovative solution to this problem is the use of [django-dynaform](https://pypi.org/project/django-dynaform/) library, which introduces a two-table structure for defining table structures and data in Django applications. This approach offers flexibility and agility, allowing developers to adapt to changing requirements without the need to create separate tables for temporary data.

## Understanding the Issue
Traditional approaches to managing dynamic database structures often involve creating tables dynamically or altering existing tables based on runtime requirements. However, these approaches can lead to data inconsistencies, template mismatches, and versioning challenges. To address these issues, the two-table structure introduced by Dynaform separates table structure definitions from actual data, providing a more flexible and manageable solution.

## Approach with Dynaform Library
The [django-dynaform](https://pypi.org/project/django-dynaform/) library introduces a novel approach to managing dynamic database structures in Django applications. Instead of directly defining tables in the database, django-dynaform utilizes a two-table structure consisting of:

1. **Table Structure Table:** This table stores metadata about table structures, including field names, data types, and relationships. The Admin user can define and modify table structures in runtime, similar to defining Django models.
2. **Data Table:** This table stores actual data records corresponding to the defined table structures. Data can be inserted, updated, or deleted through admin pannel.

## Benefits of the Two-Table Structure
The two-table structure introduced by Dynaform offers several benefits:

1. **Flexibility:** Admin users can define table structures and manage data dynamically at runtime, without the need for manual table creation or alteration.
2. **Template Engine Integration:** Dynaform seamlessly integrates with Django's template engine, allowing admin users to modify interface templates based on table structures defined in the Table Structure Table. This enables dynamic rendering of interfaces based on the current data schema.
3. **Agility:** The two-table structure facilitates rapid prototyping and iteration, as developers can quickly adapt to changing requirements by modifying table structures and data without affecting existing database schema.
4. **No Need for Temporary Tables:** With django-dynaform, there's no need to create separate tables for temporary data storage. Admin users can define temporary data structures on-the-fly and manage data within the same framework.

## Example Implementation
Let's consider a scenario where a Django application needs to collect user-generated data with varying structures. By using Dynaform, developers can define table structures dynamically based on user input, store corresponding data records, and generate interface templates on-the-fly. This enables the application to adapt to evolving data requirements without downtime or schema migrations.
Please visit [here](https://github.com/loghmanb/django-dynaform/tree/main/example)

## Conclusion
The two-table structure introduced by Dynaform revolutionizes the way Django developers manage dynamic database table definitions. By separating table structure definitions from data records, Dynaform offers flexibility, agility, and seamless integration with Django's ORM and template engine. With Dynaform, developers can embrace dynamic data requirements with confidence, knowing that they have a powerful tool at their disposal for managing dynamic database structures in Django applications.
