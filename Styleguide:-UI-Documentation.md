# Welcome to the Curricula UI wiki!

## Curricula UI Documentation 📑 

This is a living document.
For, recent versions of the Curricula API please checkout @latest from the repository.

| Component                                                            | Model           | Purpose                                                            |  
| -------------                                                        | -------------   | -------------                                                      |  
| [create-category-component](#curricula-category)                  | [Category](#category)      | to create a category for a Curriculum |  
| [create-curriculum-page-component](#curricula-curriculum)         | [Curriculum](#curriculum)  | to create a Curriculum
| [create-skill-component](#create-skill-component)                    | [Skill](#skill)            | to create skills for a Curriculum                                       
| [navbar-component](#navbar-component)                                | *Not Applicable*              | to provide navigation links to different sections of application                                       
| [popup-component](#popup-component)                                  | [Category](#category) , [Skill](#skill.ts)  | to create a new category and add skills to a Curriculum                                       
| [search-curriculum-component](#search-curriculum-component)          | [Curriculum](#curriculum)  | to search for a Curriculum                                       
| [view-all-visualizations-component](#view-all-visualizations-component)  | [Visualization](#visualization)  | to view all visualizations                                        
| [visualization-component](#visualization-component)                  | [Visualization](#visualization)      | to render a visualization for a generated *Curricula*                     |                                       

---

## Component Models

### *Category*

| Model           | Purpose          |  
| -------------   | -------------    |  
| [Category](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/models/category.ts)      | to create a category for a Curriculum |  

### *Curriculum*

| Model           | Purpose          |  
| -------------   | -------------    |  
| [Curriculum](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/models/curriculum.ts)      | to create a Curriculum |  

### *Skill*

| Model           | Purpose          |  
| -------------   | -------------    |  
| [Skill](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/models/skill.ts)      | to create skills for a Curriculum |  

### *Visualization*

| Model           | Purpose          |  
| -------------   | -------------    |  
| [Visualization](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/models/visualization.ts)      | to view and render a visualization for a generated *Curricula* |  

[Top 🔼 ](#curricula-ui-documentation-)
---

## UI Component Methods

### curricula-category
File: *curricula-category.ts*

| Methods                                                              | Model           | Purpose                                                            |  
| -------------                                                        | -------------   | -------------                                                      |  
| [apiGetAllCategories()](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/remote/curricula-category.ts)                  | [Category](#category)      | to get all categories |  
| [apiSaveOneCategory(categoryToCreate: Category)](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/remote/curricula-category.ts)                  | [Category](#category)      | to create a category for a Curriculum |  

### curricula-curriculum
File: *curricula-curriculum.ts*

| Methods                                                              | Model           | Purpose                                                            |  
| -------------                                                        | -------------   | -------------                                                      |  
| [apiGetAllCurricula()](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/remote/curricula-curriculum.ts)                  | [Curriculum](#curriculum)      | to get all *curricula* |  

### curricula-skills-api
File: *curricula-skills-api.ts*

| Methods                                                              | Model           | Purpose                                                            |  
| -------------                                                        | -------------   | -------------                                                      |  

[Top 🔼 ](#curricula-ui-documentation-)
---
  
### Curricula API Methods