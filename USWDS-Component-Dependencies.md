 This page outlines the dependency and usage relationships among components, detailing which components depend on others or are used by others. Keep these relationships in mind when selecting a component to develop.

### Component Dependencies
The table below lists the components included within each component to reduce redundancy and promote reuse. Cells left blank are not applicable for that component.

*Note: The table is for general guidance rather than as a strict requirement. Feel free to deviate for a component's specific needs.* 

| Component                                                                               | Composed of | Used by | Notes |
|---|---|---|---|
| [Accordion](https://designsystem.digital.gov/components/accordion/)                     |  |  |  |
| [Alert](https://designsystem.digital.gov/components/alert/)                             |  | `Validation`, `Site Alert` | Contains a `Link` component in examples but it isn't essential to this component's structure |
| [Banner](https://designsystem.digital.gov/components/banner/)                           |  |  | May use `Accordion` component but has different structure than library's `Accordion Item`. |
| [Breadcrumb](https://designsystem.digital.gov/components/breadcrumb/)                   |  |  |  |
| [Button](https://designsystem.digital.gov/components/button/)                           |  | `Button Group`, `Footer`, `Validation`, `Modal`, `Search` |  |
| [Button Group](https://designsystem.digital.gov/components/button-group/)               | `Button` | `Modal` |  |
| [Card](https://designsystem.digital.gov/components/card/)                               |  |  | Contains a Button component in examples but believe it isn't essential to this component's structure |
| [Character Count](https://designsystem.digital.gov/components/character-count/)         | `Text Input`  |  | Contains a wrapper `usa-form` but believe it isn't essential to this component's structure. Also contains a `usa-form-group` class that may be added. |
| [Checkbox](https://designsystem.digital.gov/components/checkbox/)                       |  |  | Contains a wrapper `usa-form` but it isn't essential to this component's structure | 
| [Collection](https://designsystem.digital.gov/components/collection/)                   | `Link`, `Icon`, `Tag` |  | Contains `Tag` but the `usa-tag` class is applied to a `<li>` versus the library's current implementation on a `<span>`. |
| [Combo Box](https://designsystem.digital.gov/components/combo-box/)                     |  |  |  |
| [Data Visualizations](https://designsystem.digital.gov/components/data-visualizations/) |  |  |  |
| [Date Picker](https://designsystem.digital.gov/components/date-picker/)                 | `Text Input` | `Date Range Picker` |  Contains a `usa-form-group` wrapper | 
| [Date Range Picker](https://designsystem.digital.gov/components/date-range-picker/)     | `Date Picker` |  | Contains a `usa-form-group` wrapper |
| [File Input](https://designsystem.digital.gov/components/file-input/)                   |  |  | Contains a `usa-form-group` wrapper |
| [Footer](https://designsystem.digital.gov/components/footer/)                           | `Text Input`, `Button`, `List` |  | `List` component needs to be added |
| [Form](https://designsystem.digital.gov/components/form/)                               |  |  | Contains no component code |
| [Header](https://designsystem.digital.gov/components/header/)                           | `Search` |  | Contains `Accordion` styling but is structurally different than the library's current Accordion and Accordion Item components |
| [Icon](https://designsystem.digital.gov/components/icon/)                               |  | `Collection`, `Icon List`, `Input Prefix/Suffix`, `Modal`, `Pagination` | `Collection` applies extra classes to the library's `Icon` component's `<svg>` |
| [Icon List](https://designsystem.digital.gov/components/icon-list/)                     | `Icon` |  |  |
| [Identifier](https://designsystem.digital.gov/components/identifier)                    | `Link` |  | `Identifier` applies additional classes on top of those in `Link`'s component code |
| [In-Page Navigation](https://designsystem.digital.gov/components/in-page-navigation/)   |  |  |  |
| [Input Mask](https://designsystem.digital.gov/components/input-mask/)                   | `Text Input` |  | | Contains a wrapper `usa-form` but it isn't essential to this component's structure. The library's `Text Input` implementation would need to be extended to support this component's usage. |
| [Input Prefix/Suffix](https://designsystem.digital.gov/components/input-prefix-suffix/) | `Icon` , `Text Input` |  | Contains a wrapper `usa-form` but it isn't essential to this component's structure. The library's `Text Input` implementation would need to be extended to support this component's usage. |
| [Language Selector](https://designsystem.digital.gov/components/language-selector/)     | `Button`, `Checkbox`, `Checkbox Item`, `Text Input` |  | Has several implementations that use different components. 3+ languages pattern contains `Accordion` styling but is structurally different. Preferred language pattern contains a wrapper `usa-form`. |
| [Link](https://designsystem.digital.gov/components/link/)                               |  | `Collection`, `Identifier` |  |
| [List](https://designsystem.digital.gov/components/list/)                               |  | `Footer`, `Summary Box` |  |
| [Memorable Date](https://designsystem.digital.gov/components/memorable-date/)           | `Select`, `Text Input` |  | Contains `usa-form-group` wrappers.  The library's `Text Input` implementation would need to be extended to support this component's usage. |
| [Modal](https://designsystem.digital.gov/components/modal/)                             | `Button`, `Button Group`, `Icon`, `Prose` |  |  |
| [Pagination](https://designsystem.digital.gov/components/pagination/)                   | `Icon` |  |  |
| [Process List](https://designsystem.digital.gov/components/process-list/)               |  |  |  |
| [Prose](https://designsystem.digital.gov/components/prose/)                             |  | `Modal` |  |
| [Radio Buttons](https://designsystem.digital.gov/components/radio-buttons/)             |  |  | Contains a wrapper `usa-form`, but it isn't essential to this component's structure |
| [Range Slider](https://designsystem.digital.gov/components/range-slider/)               |  |  | Contains a wrapper `usa-form`, but it isn't essential to this component's structure | 
| [Search](https://designsystem.digital.gov/components/search/)                           | `Text Input`, `Button` | `Header` | The library's `Text Input` implementation may be extended to support this component's usage. |
| [Select](https://designsystem.digital.gov/components/select/)                           |  | `Memorable Date` | Contains a wrapper `usa-form`, but it isn't essential to this component's structure |
| [Side Navigation](https://designsystem.digital.gov/components/side-navigation/)         |  |  |  | 
| [Site Alert](https://designsystem.digital.gov/components/site-alert/)                   | `Alert` |  | | Contains a `Link` component in examples but it isn't essential to this component's structure |
| [Step Indicator](https://designsystem.digital.gov/components/step-indicator/)           |  |  |  |
| [Summary Box](https://designsystem.digital.gov/components/summary-box/)                 | `List` |  | Contains a `Link` component in examples but it isn't essential to this component's structure; uses a special `usa-summary-box__link` class though |
| [Table](https://designsystem.digital.gov/components/table/)                             |  |  |  |
| [Tag](https://designsystem.digital.gov/components/tag/)                                 |  | `Collection` |  |
| [Text Input](https://designsystem.digital.gov/components/text-input/)                   |  | `Input Mask`, `Input Prefix/Suffix`, `Footer`, `Character Count`, `Date Picker`, `Language Selector`, `Memorable Date`, `Search`, `Validation`, `Time Picker` |  |
| [Time Picker](https://designsystem.digital.gov/components/time-picker/)                 | `Text Input` |  | May need to add the `Combo Box` USWDS dependency (`comboBox?.on()`) but doesn't need `Combo Box` component within it |
| [Tooltip](https://designsystem.digital.gov/components/tooltip/)                         |  |  | Examples are shown on the `Button` component, but Tooltips may apply to anything |
| [Typography](https://designsystem.digital.gov/components/typography/)                   |  |  |  |
| [Validation](https://designsystem.digital.gov/components/validation/)                   | `Alert`, `Text Input`, `Button` |  | Contains a wrapper `usa-form`, but it isn't essential to this component's structure. `Validation` applies extra classes to the library's `Alert` component. The library's `Text Input` implementation would need to be extended to support this component's usage. |
