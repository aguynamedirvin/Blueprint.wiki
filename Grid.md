`// Input`
`.wrap`
    `@include row`

`.content`
    `@include col(8/12)`

`// Output`
`.wrap {`
  `width: 100%;`
  `max-width: 80rem;`
  `margin-left: auto;`
  `margin-right: auto;`
`}`

`.wrap:after {`
  `clear: both;`
  `content: '';`
  `display: table;`
`}`

`.content {`
  `float: left;`
  `width: 66.6666666667%;`
  `padding-left: 0.5rem;`
  `padding-right: 0.5rem;`
`}`