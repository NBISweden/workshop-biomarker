<!-- markdownlint-disable MD041 --><!-- The page title is the h1 inside the hero below -->
<!-- Layout and class names from the SciLifeLab Training Webpage Template -->
<!-- https://github.com/SciLifeLab-Training/scilifelab-training-template -->

<div class="hero" markdown>

<div class="hero__brand" markdown>
<img src="assets/scilifelab-training/logos/scilifelab-neg.png" alt="SciLifeLab" class="hero__partner-logo" style="--logo-height: 48px;">
<img src="assets/scilifelab-training/logos/nbis-neg.png" alt="NBIS" class="hero__partner-logo" style="--logo-height: 48px;">
</div>

<div class="hero__copy" markdown>

<div class="hero__title" markdown>

# Biomarker Discovery

</div>

<div class="hero__subtitle" markdown>

From theory to real world examples. A three-day workshop.

</div>

</div>

<div class="hero__actions" markdown>

- [Prerequisites](prerequisites.md){.hero-cta .hero-cta--primary}
- [FAQ](faq.md){.hero-cta}
- [Contact us](contact_us.md){.hero-cta}

</div>

</div>

<div class="cards-grid cards-grid--top" markdown>

<div class="info-card info-card--course-content" markdown>

<div class="info-card__header" markdown>
<div class="info-card__icon"><img src="assets/scilifelab-training/icons/book-stack.svg" alt="" class="info-card__icon-img"></div>

## Course content {.info-card__heading}

</div>

<div class="card-copy" markdown>

Welcome to the workshop
'Biomarker Discovery: from theory to real world examples'.

```mermaid
flowchart TD
    biomarker_discovery
    study_design
    internal_and_external_validation
    big_tabular_data
    many_more_traits_than_samples
    look_for_correlations
    care_about_predictive_power
    do_not_look_for_causation
    risk_of_overfitting
    do_not_care_about_causation
    performance_indicators
    
    biomarker_discovery --> |uses| big_tabular_data
    biomarker_discovery --> |has| study_design

    big_tabular_data --> look_for_correlations
    big_tabular_data --> care_about_predictive_power

    big_tabular_data --> |has| many_more_traits_than_samples
    many_more_traits_than_samples --> |causes| risk_of_overfitting
    risk_of_overfitting <--> internal_and_external_validation
    many_more_traits_than_samples --> |needs| internal_and_external_validation

    look_for_correlations --- do_not_look_for_causation
    care_about_predictive_power --- do_not_care_about_causation
    care_about_predictive_power --- performance_indicators
    
    
    study_design --> |helps establish| internal_and_external_validation
```

</div>

</div>

<div class="info-card info-card--learning-outcomes" markdown>

<div class="info-card__header" markdown>
<div class="info-card__icon"><img src="assets/scilifelab-training/icons/target.svg" alt="" class="info-card__icon-img"></div>

## Prerequisites {.info-card__heading}

</div>

<div class="card-copy" markdown>

Anyone that is interested in biomarker discovery is welcome.
You should know the basics of R or Python, however.

</div>

</div>

<div class="info-card info-card--topics-covered" markdown>

<div class="info-card__header" markdown>
<div class="info-card__icon"><img src="assets/scilifelab-training/icons/lightbulb.svg" alt="" class="info-card__icon-img"></div>

## Course material {.info-card__heading}

</div>

<div class="card-copy" markdown>

- Multi-Omics Factor Analysis (MOFA) exercises
- Machine learning lecture: accuracy, precision and recall,
  confusion matrix, AUC of a ROC curve
- Machine learning exercises, with solutions

See [the overview of the course material](course_material.md).

</div>

</div>

<div class="info-card info-card--keywords" markdown>

<div class="info-card__header" markdown>
<div class="info-card__icon"><img src="assets/scilifelab-training/icons/tag.svg" alt="" class="info-card__icon-img"></div>

## Keywords {.info-card__heading}

</div>

<div class="card-copy" markdown>

- Biomarker discovery
- Study design
- Validation
- Overfitting
- Machine learning
- Multi-omics
- MOFA
- R
- Python

</div>

</div>

</div>

<div class="instances-band" markdown>

<div class="instances-band__media" markdown>
<img src="assets/scilifelab-training/images/navet-band.png" alt="" class="instances-band__image">
</div>

<div class="instances-band__content" markdown>

<div class="section-title" markdown>

Explore the course

</div>

<div class="instance-grid instance-grid--band" markdown>

- [Course material](course_material.md){.instance-pill .instance-pill--current}
- [FAQ](faq.md){.instance-pill}
- [Lesson plans](lesson_plans/README.md){.instance-pill}
- [Literature](literature/README.md){.instance-pill}
- [Meeting notes](meeting_notes/README.md){.instance-pill}
- [Communication](communication.md){.instance-pill}

</div>

</div>

</div>

<div class="cards-grid cards-grid--bottom" markdown>

<div class="info-card" markdown>

<div class="info-card__header" markdown>
<div class="info-card__icon"><img src="assets/scilifelab-training/icons/person.svg" alt="" class="info-card__icon-img"></div>

## Course leaders {.info-card__heading}

</div>

<div class="people-list" markdown>

- [Prasoon Agarwal](https://nbis.se/staff/employee-7), main course leader
- [Richèl Bilderbeek](https://nbis.se/staff/employee-richel-bilderbeek), course leader

</div>

</div>

<div class="info-card" markdown>

<div class="info-card__header" markdown>
<div class="info-card__icon"><img src="assets/scilifelab-training/icons/group.svg" alt="" class="info-card__icon-img"></div>

## Course material authors {.info-card__heading}

</div>

<div class="people-list" markdown>

- Ricard Argelaguet
- Payam Emami
- Mun-Gwan Hong
- Britta Velten

</div>

</div>

</div>
