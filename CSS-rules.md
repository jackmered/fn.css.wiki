Below are all of the shorthand functional CSS rules for easy reference. Generally speaking all rules are composed by the first letter in each of the properties words. As an example "vertical-align: middle;" would become ".vam". However due to the vast amount of CSS properties this method is occasionally twisted.

## Background

```
.bgsc {
  background-size: cover;
}

.bgsct {
  background-size: contain;
}

.bgpc {
  background-position: center;
}

.bgpt {
  background-position: top;
}

.bgpr {
  background-position: right;
}

.bgpb {
  background-position: bottom;
}

.bgpl {
  background-position: left;
}

.bgrn {
  background-repeat: no-repeat;
}

.bgrx {
  background-repeat: repeat-x;
}

.bgry {
  background-repeat: repeat-y;
}

@media (min-width: 576px) {
  .sm-bgsc {
    background-size: cover;
  }

  .sm-bgsct {
    background-size: contain;
  }

  .sm-bgpc {
    background-position: center;
  }

  .sm-bgpt {
    background-position: top;
  }

  .sm-bgpr {
    background-position: right;
  }

  .sm-bgpb {
    background-position: bottom;
  }

  .sm-bgpl {
    background-position: left;
  }

  .sm-bgrn {
    background-repeat: no-repeat;
  }

  .sm-bgrx {
    background-repeat: repeat-x;
  }

  .sm-bgry {
    background-repeat: repeat-y;
  }
}

@media (min-width: 768px) {
  .md-bgsc {
    background-size: cover;
  }

  .md-bgsct {
    background-size: contain;
  }

  .md-bgpc {
    background-position: center;
  }

  .md-bgpt {
    background-position: top;
  }

  .md-bgpr {
    background-position: right;
  }

  .md-bgpb {
    background-position: bottom;
  }

  .md-bgpl {
    background-position: left;
  }

  .md-bgrn {
    background-repeat: no-repeat;
  }

  .md-bgrx {
    background-repeat: repeat-x;
  }

  .md-bgry {
    background-repeat: repeat-y;
  }
}

@media (min-width: 992px) {
  .lg-bgsc {
    background-size: cover;
  }

  .lg-bgsct {
    background-size: contain;
  }

  .lg-bgpc {
    background-position: center;
  }

  .lg-bgpt {
    background-position: top;
  }

  .lg-bgpr {
    background-position: right;
  }

  .lg-bgpb {
    background-position: bottom;
  }

  .lg-bgpl {
    background-position: left;
  }

  .lg-bgrn {
    background-repeat: no-repeat;
  }

  .lg-bgrx {
    background-repeat: repeat-x;
  }

  .lg-bgry {
    background-repeat: repeat-y;
  }
}

@media (min-width: 1200px) {
  .xl-bgsc {
    background-size: cover;
  }

  .xl-bgsct {
    background-size: contain;
  }

  .xl-bgpc {
    background-position: center;
  }

  .xl-bgpt {
    background-position: top;
  }

  .xl-bgpr {
    background-position: right;
  }

  .xl-bgpb {
    background-position: bottom;
  }

  .xl-bgpl {
    background-position: left;
  }

  .xl-bgrn {
    background-repeat: no-repeat;
  }

  .xl-bgrx {
    background-repeat: repeat-x;
  }

  .xl-bgry {
    background-repeat: repeat-y;
  }
}
```

## Border

```
.bd {
  border-style: solid;
  border-width: 1px;
}

.bdt {
  border-top-style: solid;
  border-top-width: 1px;
}

.bdr {
  border-right-style: solid;
  border-right-width: 1px;
}

.bdb {
  border-bottom-style: solid;
  border-bottom-width: 1px;
}

.bdl {
  border-left-style: solid;
  border-left-width: 1px;
}

.bdw0 {
  border-width: 0;
}

.bdw0-25 {
  border-width: 0.0625rem;
}

.bdw0-5 {
  border-width: 0.125rem;
}

.bdw1 {
  border-width: 0.25rem;
}

.bdw2 {
  border-width: 0.5rem;
}

.bdw3 {
  border-width: 0.75rem;
}

.bdw4 {
  border-width: 1rem;
}

.bdrd0-125 {
  border-radius: 0.125rem;
}

.bdrd0-25 {
  border-radius: 0.25rem;
}

.bdrd0-5 {
  border-radius: 0.5rem;
}

.bdrd0-75 {
  border-radius: 0.75rem;
}

.bdrd1 {
  border-radius: 1rem;
}

.bdrd100 {
  border-radius: 100%;
}

@media (min-width: 576px) {
  .sm-bd {
    border-style: solid;
    border-width: 1px;
  }

  .sm-bdt {
    border-top-style: solid;
    border-top-width: 1px;
  }

  .sm-bdr {
    border-right-style: solid;
    border-right-width: 1px;
  }

  .sm-bdb {
    border-bottom-style: solid;
    border-bottom-width: 1px;
  }

  .sm-bdl {
    border-left-style: solid;
    border-left-width: 1px;
  }

  .sm-bdw0 {
    border-width: 0;
  }

  .sm-bdw0-25 {
    border-width: 0.0625rem;
  }

  .sm-bdw0-5 {
    border-width: 0.125rem;
  }

  .sm-bdw1 {
    border-width: 0.25rem;
  }

  .sm-bdw2 {
    border-width: 0.5rem;
  }

  .sm-bdw3 {
    border-width: 0.75rem;
  }

  .sm-bdw4 {
    border-width: 1rem;
  }

  .sm-bdrd0-125 {
    border-radius: 0.125rem;
  }

  .sm-bdrd0-25 {
    border-radius: 0.25rem;
  }

  .sm-bdrd0-5 {
    border-radius: 0.5rem;
  }

  .sm-bdrd0-75 {
    border-radius: 0.75rem;
  }

  .sm-bdrd1 {
    border-radius: 1rem;
  }

  .sm-bdrd100 {
    border-radius: 100%;
  }
}

@media (min-width: 768px) {
  .md-bd {
    border-style: solid;
    border-width: 1px;
  }

  .md-bdt {
    border-top-style: solid;
    border-top-width: 1px;
  }

  .md-bdr {
    border-right-style: solid;
    border-right-width: 1px;
  }

  .md-bdb {
    border-bottom-style: solid;
    border-bottom-width: 1px;
  }

  .md-bdl {
    border-left-style: solid;
    border-left-width: 1px;
  }

  .md-bdw0 {
    border-width: 0;
  }

  .md-bdw0-25 {
    border-width: 0.0625rem;
  }

  .md-bdw0-5 {
    border-width: 0.125rem;
  }

  .md-bdw1 {
    border-width: 0.25rem;
  }

  .md-bdw2 {
    border-width: 0.5rem;
  }

  .md-bdw3 {
    border-width: 0.75rem;
  }

  .md-bdw4 {
    border-width: 1rem;
  }

  .md-bdrd0-125 {
    border-radius: 0.125rem;
  }

  .md-bdrd0-25 {
    border-radius: 0.25rem;
  }

  .md-bdrd0-5 {
    border-radius: 0.5rem;
  }

  .md-bdrd0-75 {
    border-radius: 0.75rem;
  }

  .md-bdrd1 {
    border-radius: 1rem;
  }

  .md-bdrd100 {
    border-radius: 100%;
  }

}

@media (min-width: 992px) {
  .lg-bd {
    border-style: solid;
    border-width: 1px;
  }

  .lg-bdt {
    border-top-style: solid;
    border-top-width: 1px;
  }

  .lg-bdr {
    border-right-style: solid;
    border-right-width: 1px;
  }

  .lg-bdb {
    border-bottom-style: solid;
    border-bottom-width: 1px;
  }

  .lg-bdl {
    border-left-style: solid;
    border-left-width: 1px;
  }

  .lg-bdw0 {
    border-width: 0;
  }

  .lg-bdw0-25 {
    border-width: 0.0625rem;
  }

  .lg-bdw0-5 {
    border-width: 0.125rem;
  }

  .lg-bdw1 {
    border-width: 0.25rem;
  }

  .lg-bdw2 {
    border-width: 0.5rem;
  }

  .lg-bdw3 {
    border-width: 0.75rem;
  }

  .lg-bdw4 {
    border-width: 1rem;
  }

  .lg-bdrd0-125 {
    border-radius: 0.125rem;
  }

  .lg-bdrd0-25 {
    border-radius: 0.25rem;
  }

  .lg-bdrd0-5 {
    border-radius: 0.5rem;
  }

  .lg-bdrd0-75 {
    border-radius: 0.75rem;
  }

  .lg-bdrd1 {
    border-radius: 1rem;
  }

  .lg-bdrd100 {
    border-radius: 100%;
  }
}

@media (min-width: 1200px) {
  .xl-bd {
    border-style: solid;
    border-width: 1px;
  }

  .xl-bdt {
    border-top-style: solid;
    border-top-width: 1px;
  }

  .xl-bdr {
    border-right-style: solid;
    border-right-width: 1px;
  }

  .xl-bdb {
    border-bottom-style: solid;
    border-bottom-width: 1px;
  }

  .xl-bdl {
    border-left-style: solid;
    border-left-width: 1px;
  }

  .xl-bdw0 {
    border-width: 0;
  }

  .xl-bdw0-25 {
    border-width: 0.0625rem;
  }

  .xl-bdw0-5 {
    border-width: 0.125rem;
  }

  .xl-bdw1 {
    border-width: 0.25rem;
  }

  .xl-bdw2 {
    border-width: 0.5rem;
  }

  .xl-bdw3 {
    border-width: 0.75rem;
  }

  .xl-bdw4 {
    border-width: 1rem;
  }

  .xl-bdrd0-125 {
    border-radius: 0.125rem;
  }

  .xl-bdrd0-25 {
    border-radius: 0.25rem;
  }

  .xl-bdrd0-5 {
    border-radius: 0.5rem;
  }

  .xl-bdrd0-75 {
    border-radius: 0.75rem;
  }

  .xl-bdrd1 {
    border-radius: 1rem;
  }

  .xl-bdrd100 {
    border-radius: 100%;
  }
}
```

### Colors

Color rules are not responsive, this is to keep the total filesize down.

```
.cl-white {
  color: var(--fn-white);
}

.bg-white {
  background-color: var(--fn-white);
}

.bd-white {
  border-color: var(--fn-white);
}

.clh-white:hover,
.clh-white:focus {
  color: var(--fn-white);
}

.bgh-white:hover,
.bgh-white:focus {
  background-color: var(--fn-white);
}

.bdh-white:hover,
.bdh-white:focus {
  border-color: var(--fn-white);
}

.cl-body {
  color: var(--fn-body);
}

.bg-body {
  background-color: var(--fn-body);
}

.bd-body {
  border-color: var(--fn-body);
}

.clh-body:hover,
.clh-body:focus {
  color: var(--fn-body);
}

.bgh-body:hover,
.bgh-body:focus {
  background-color: var(--fn-body);
}

.bdh-body:hover,
.bdh-body:focus {
  border-color: var(--fn-body);
}

.cl-primary {
  color: var(--fn-primary);
}

.bg-primary {
  background-color: var(--fn-primary);
}

.bd-primary {
  border-color: var(--fn-primary);
}

.clh-primary:hover,
.clh-primary:focus {
  color: var(--fn-primary);
}

.bgh-primary:hover,
.bgh-primary:focus {
  background-color: var(--fn-primary);
}

.bdh-primary:hover,
.bdh-primary:focus {
  border-color: var(--fn-primary);
}

.cl-secondary {
  color: var(--fn-secondary);
}

.bg-secondary {
  background-color: var(--fn-secondary);
}

.bd-secondary {
  border-color: var(--fn-secondary);
}

.clh-secondary:hover,
.clh-secondary:focus {
  color: var(--fn-secondary);
}

.bgh-secondary:hover,
.bgh-secondary:focus {
  background-color: var(--fn-secondary);
}

.bdh-secondary:hover,
.bdh-secondary:focus {
  border-color: var(--fn-secondary);
}

.cl-success {
  color: var(--fn-success);
}

.bg-success {
  background-color: var(--fn-success);
}

.bd-success {
  border-color: var(--fn-success);
}

.clh-success:hover,
.clh-success:focus {
  color: var(--fn-success);
}

.bgh-success:hover,
.bgh-success:focus {
  background-color: var(--fn-success);
}

.bdh-success:hover,
.bdh-success:focus {
  border-color: var(--fn-success);
}

.cl-info {
  color: var(--fn-info);
}

.bg-info {
  background-color: var(--fn-info);
}

.bd-info {
  border-color: var(--fn-info);
}

.clh-info:hover,
.clh-info:focus {
  color: var(--fn-info);
}

.bgh-info:hover,
.bgh-info:focus {
  background-color: var(--fn-info);
}

.bdh-info:hover,
.bdh-info:focus {
  border-color: var(--fn-info);
}

.cl-warning {
  color: var(--fn-warning);
}

.bg-warning {
  background-color: var(--fn-warning);
}

.bd-warning {
  border-color: var(--fn-warning);
}

.clh-warning:hover,
.clh-warning:focus {
  color: var(--fn-warning);
}

.bgh-warning:hover,
.bgh-warning:focus {
  background-color: var(--fn-warning);
}

.bdh-warning:hover,
.bdh-warning:focus {
  border-color: var(--fn-warning);
}

.cl-danger {
  color: var(--fn-danger);
}

.bg-danger {
  background-color: var(--fn-danger);
}

.bd-danger {
  border-color: var(--fn-danger);
}

.clh-danger:hover,
.clh-danger:focus {
  color: var(--fn-danger);
}

.bgh-danger:hover,
.bgh-danger:focus {
  background-color: var(--fn-danger);
}

.bdh-danger:hover,
.bdh-danger:focus {
  border-color: var(--fn-danger);
}

.cl-light {
  color: var(--fn-light);
}

.bg-light {
  background-color: var(--fn-light);
}

.bd-light {
  border-color: var(--fn-light);
}

.clh-light:hover,
.clh-light:focus {
  color: var(--fn-light);
}

.bgh-light:hover,
.bgh-light:focus {
  background-color: var(--fn-light);
}

.bdh-light:hover,
.bdh-light:focus {
  border-color: var(--fn-light);
}

.cl-dark {
  color: var(--fn-dark);
}

.bg-dark {
  background-color: var(--fn-dark);
}

.bd-dark {
  border-color: var(--fn-dark);
}

.clh-dark:hover,
.clh-dark:focus {
  color: var(--fn-dark);
}

.bgh-dark:hover,
.bgh-dark:focus {
  background-color: var(--fn-dark);
}

.bdh-dark:hover,
.bdh-dark:focus {
  border-color: var(--fn-dark);
}
```