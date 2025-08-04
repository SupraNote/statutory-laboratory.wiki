# Acts
data-* attributes for describing statutes and their values.

`[data-role]`
* `block-enumerated-list-lead-in`
* `block-enumerated-list-item`
* `inline-enumerated-list-lead-in`
* `inline-enumerated-list-item`

If `data-role` attribute value is `data-block-enumerated-list-item`, then there must also be specified the `data-list-lead-in-reference`, `data-list-item-value`, and data-list-item-position.

81-1506(2)(b)
* `data-list-lead-in-reference="#81-1506(2)"`
* `data-list-item-value="b"`
* `data-list-item-position="2.2"` (contextual ordinals; convert alphabetical characters to numbers).

# Laws

Header pattern.
```
<body class="LegislativeBill">
  <header class="era1">
    <p class="billNumber">Legislative Bill [#]</p>
    <p class="approved">Approved by the Governor <time datetime="YYYY-MM-DD">MMMM dd, yyyy</time></p>
    <p class="introducedBy"></p>
    <p class="billTitle"></p>
  </header>
  <main>. . .</main>
</body>
```
Section pattern.
```
<main>
  <section id="s[#]">
    <p>
      <span class=designator-label">Section</span>
      <span class="designator-value">[#]</span>
      <span class="content"><ins>[text]</ins> <del>[text]</del>
    </p>
  </section>
</main>
```
