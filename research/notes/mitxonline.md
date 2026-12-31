# MITx Online — Course run selectors

[courses/models.py](https://github.com/mitodl/mitxonline/blob/9bfb9971af85586926e068af6346f7e00866b144/courses/models.py)

CourseRunQuerySet around lines 1594–1641 distinguishes ended and future registration with timestamp filters, allowing a null end in its enrollable filter. Require both instants for a visible countdown and share one end-exclusive predicate across views and writes.
