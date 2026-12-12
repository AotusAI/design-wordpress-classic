---
name: WordPress (classic theme) design rules
description: WordPress (classic theme) design edit rules. Use when editing WordPress source from Design Mode or for design changes in that stack.
trigger: manual
---
# WordPress (classic theme): Design Mode edit rules

Classic WordPress theme: PHP templates (header.php, page.php, template-parts/). Change classes in the markup and keep PHP tags intact. Enqueue new CSS in functions.php with wp_enqueue_style. Never edit post content from Design Mode ("Edit this content in the WordPress editor"). Escape output (esc_html, esc_attr, esc_url).
