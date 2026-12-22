# Scholique

**AI-powered academic material transformation for university students.**

Scholique is an Educational Technology (EdTech) platform that transforms
academic materials into structured, comprehensive study notes. Students
upload their course documents, and Scholique analyzes the material,
identifies its chapter structure, and generates notes that can be
exported as a PDF.

> **Product stage:** MVP planning and validation. The features below
> describe the scope in the business plan; they should not be read as a
> claim that every feature is already live.

## The Problem

University students regularly work with large volumes of academic
material, including PDFs, presentation slides, journals, and textbooks.
Dense documents, complex terminology, and inconsistent document
structures can make it time-consuming to organize material into useful
study notes.

Generic AI tools can help, but often require users to write detailed
prompts and manually organize the output. Scholique aims to provide a
focused workflow for turning academic source material into organized
study resources.

## What Scholique Does

Scholique focuses on **academic document transformation**, rather than
functioning as a general-purpose chatbot.

The intended workflow is:

1.  Upload academic material.
2.  Let Scholique analyze the document.
3.  Automatically identify chapters and subtopics.
4.  Generate structured, comprehensive study notes based on the source.
5.  Export the notes as a PDF for studying or printing.

## MVP Features

  -----------------------------------------------------------------------
  Feature                 Description             Stage
  ----------------------- ----------------------- -----------------------
  **AI Note Generator**   Transforms academic PDF MVP
                          content into            
                          comprehensive,          
                          structured study notes. 

  **Automatic Chapter     Identifies and          MVP
  Detection**             organizes document      
                          sections into chapters  
                          and subtopics.          

  **PDF Export**          Converts generated      MVP
                          notes into a            
                          downloadable,           
                          print-ready PDF.        
  -----------------------------------------------------------------------

## Planned Features

These features are part of the longer-term product direction and are
**not part of the initial MVP**.

  -----------------------------------------------------------------------
  Feature                 Description             Planned stage
  ----------------------- ----------------------- -----------------------
  **AI Study Assistant**  Interactive             Phase 2
                          question-and-answer     
                          assistant grounded in a 
                          user's uploaded         
                          documents.              

  **AI Quiz Generator**   Generates practice      Phase 2
                          questions based on      
                          uploaded academic       
                          material.               

  **AI Flashcards**       Creates flashcards to   Phase 3
                          help students review    
                          important concepts.     

  **Study Planner**       Helps students organize Phase 3
                          their study schedules.  
  -----------------------------------------------------------------------

## Product Principles

-   **Preserve academic structure:** Keep the logical flow of chapters
    and subtopics from the source material.
-   **Prioritize useful notes:** Generate comprehensive notes that
    retain important concepts and information.
-   **Make the workflow straightforward:** Minimize the need for users
    to write complex prompts.
-   **Provide practical output:** Make generated notes available as PDF
    documents.
-   **Use resources responsibly:** Apply fair-use limits to help manage
    AI processing and infrastructure costs.
-   **Protect user materials:** Treat document security, privacy, and
    responsible file handling as product requirements.

## Pricing Model

The business plan describes a freemium model with subscription and
one-time purchase options.

  ------------------------------------------------------------------------
  Plan                                         Price Included usage
  --------------------- ---------------------------- ---------------------
  **Free**                                       Rp0 Up to 3 PDF documents
                                                     per month, with basic
                                                     AI note generation.

  **One-Time Package**                      Rp15.000 3 structured note
                                                     generations.

  **Pro Monthly**                     Rp39.000/month Up to 30 PDF
                                                     documents per month,
                                                     subject to the
                                                     Fair-Use Policy;
                                                     automatic chapter
                                                     detection and PDF
                                                     export.

  **Pro Semester**              Rp180.000 / 6 months Pro Monthly features
                                                     and usage allowance,
                                                     paid upfront for six
                                                     months.
  ------------------------------------------------------------------------

Prices and allowances reflect the business-plan proposal and may change
after product and market validation.

## Market Validation

Before wider commercialization, the business plan proposes:

-   A closed beta involving **20--30 active university students** from
    different disciplines.
-   Testing with approximately **50 variations of university course
    PDFs**.
-   Evaluating text-processing accuracy and chapter/subtopic detection.
-   Reviewing the visual quality and usability of generated notes.
-   Measuring AI API cost per processed document.

These are planned validation activities, not completed results.

## Team

Scholique is being developed by a three-person founding team.

  -----------------------------------------------------------------------
  Name                    Role                    Responsibility
  ----------------------- ----------------------- -----------------------
  **Louie Hansen Linadi** Founder & Lead Frontend Business planning, team
                          Developer               coordination, web
                                                  interface integration,
                                                  interactive user-facing
                                                  features, and market
                                                  validation.

  **Steven Budiman        Co-Founder & Lead       Backend architecture,
  Wijaya**                Backend/AI Engineer     PDF processing, AI
                                                  model/API integration,
                                                  AI compute-cost
                                                  optimization, and data
                                                  security.

  **Steven Lie**          Co-Founder & Lead UI/UX User research,
                          Designer                interface and visual
                                                  design, PDF output
                                                  layout, and usability
                                                  testing.
  -----------------------------------------------------------------------

## Long-Term Direction

Over the next three to five years, Scholique aims to grow from an
academic document-processing tool into an integrated platform for
independent learning and study productivity. Its longer-term direction
includes expanding learning features, building stable customer
retention, and developing partnerships with universities in Indonesia.

## Repository Status

This README describes the product and business scope in the Scholique
business plan. It does not document implementation details such as
installation, environment variables, deployment, API routes, or
architecture because those technical specifications are not established
in the source document.

As the software implementation takes shape, add sections for:

-   Technology stack and system architecture
-   Local development setup
-   Environment variables
-   Database and storage setup
-   API documentation
-   Testing and contribution workflow
-   Deployment instructions

------------------------------------------------------------------------

*Scholique --- Transform academic materials into structured study
resources.*
