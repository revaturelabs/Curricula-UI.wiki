# Welcome to the Curricula UI wiki!

## Curricula API Documentation

This is a living document.
For, recent versions of the Curricula API please checkout @latest from the repository.

| Component                                                            | Model           | Purpose                                                            |  
| -------------                                                        | -------------   | -------------                                                      |  
| [create-category-component](#curricula-category.ts)                  | [Category](#category.ts)      | to create a category for a Curriculum |  
| [create-curriculum-page-component](#curricula-curriculum.ts)         | [Curriculum](#curriculum.ts)  | to create a Curriculum
| [create-skill-component](#create-skill-component)                    | [Skill](#skill.ts)            | to create skills for a Curriculum                                       
| [navbar-component](#navbar-component)                                | *Not Applicable*              | to provide navigation links to different sections of application                                       
| [popup-component](#popup-component)                                  | [Category](#category.ts) , [Skill](#skill.ts)  | to create a new category and add skills to a Curriculum                                       
| [search-curriculum-component](#search-curriculum-component)          | [Curriculum](#curriculum.ts)  | to search for a Curriculum                                       
| [view-all-visualizations-component](#view-all-visualizations-component)  | [Visualization](#visualization.ts)  | to view all visualizations                                        
| [visualization-component](#visualization-component)                  | [Visualization](#visualization.ts)      | to render a visualization for a generated *Curricula*                     |                                       

---

## API Component Models

| Model           | Purpose          |  
| -------------   | -------------    |  
| [Category](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/models/category.ts)      | to create a category for a Curriculum |  


## API Component Methods

## curricula-category.ts

| Methods                                                              | Model           | Purpose                                                            |  
| -------------                                                        | -------------   | -------------                                                      |  
| [apiGetAllCategories()](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/remote/curricula-category.ts)                  | [Category](#category.ts)      | to create a category for a Curriculum |  
| [apiSaveOneCategory(categoryToCreate: Category)](https://raw.githubusercontent.com/revaturelabs/Curricula-UI/dev/src/remote/curricula-category.ts)                  | [Category](#category.ts)      | to create a category for a Curriculum | 
 







### Curricula API Methods