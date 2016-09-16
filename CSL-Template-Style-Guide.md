#CSL Template Style Guide

##CSL Template Default LESS Typography
| LESS Varible / HTML Tag          | Base Font Modifier   | Pixel Font Size | Point Font Size |
|----------------------------------|----------------------|-----------------|-----------------|
| @formLabelFontSize               | @baseFontSize + 0px  | 16px            | 12pt            |
| @formInputFontSize               | @baseFontSize + 0px  | 16px            | 12pt            |
| @moduleTitleFontSize             | @baseFontSize - 2px  | 14px            | 11pt            |
| @moduleLinkFontSize              | @baseFontSize - 4px  | 12px            | 9pt             |
| @moduleBodyFontSize              | @baseFontSize - 4px  | 12px            | 9pt             |
| @headModuleFontSize              | @baseFontSize - 3px  | 13px            | 10pt            |
| @accordionFontSize               | @baseFontSize - 2px  | 14px            | 11pt            |
| @dropdownFontSize                | @baseFontSize - 4px  | 12px            | 9pt             |
| \<h1\>\</h1\>                    | @baseFontSize + 10px | 26px            | 20pt            |
| \<h2\>\</h2\>                    | @baseFontSize + 1px  | 17px            | 13pt            |
| \<h3\>\</h3\>                    | @baseFontSize + 0px  | 16px            | 12pt            |
| \<h4\>\</h4\>                    | @baseFontSize - 1px  | 15px            | 11pt            |
| \<h5\>\</h5\>                    | @baseFontSize - 2px  | 14px            | 11pt            |
| \<h6\>\</h6\>                    | @baseFontSize - 3px  | 13px            | 10pt            |
| \<h1\>\<small\>\</small\>\</h1\> | @baseFontSize + 8px  | 24px            | 18pt            |
| \<h2\>\<small\>\</small\>\</h2\> | @baseFontSize - 1px  | 15px            | 11pt            |
| \<h3\>\<small\>\</small\>\</h3\> | @baseFontSize - 2px  | 14px            | 11pt            |
| \<h4\>\<small\>\</small\>\</h4\> | @baseFontSize - 3px  | 13px            | 10pt            |
| \<h5\>\<small\>\</small\>\</h5\> | @baseFontSize - 4px  | 12px            | 9pt             |

##CSL Template Default LESS Color Themes					
@sansFontFamily	Arial, Helvetica, sans-serif			
@serifFontFamily	"Times New Roman", Times, serif			
				
@baseFontSize	16px			
@baseFontFamily	@sansFontFamily			
@headingsFontFamily	@serifFontFamily			
@headingsFontWeight	bold			
@moduleTitleFontFamily	@sansFontFamily			
@moduleTitleFontWeight	normal			
@moduleBodyFontFamily	@sansFontFamily			
@moduleLinkFontWeight	bold			
				
@formLabelFontFamily	@sansFontFamily			
@formLabelFontWeight	normal			
@formInputFontFamily	@sansFontFamily			
@formInputFontWeight	normal			
				
@accordionFontFamily	@sansFontFamily			
@accordionFontWeight	normal			
@dropdownFontFamily	@sansFontFamily			
@dropdownFontWeight	bold			

| LESS Variable            | csl_default | csl_blue | csl_green | csl_red | csl_purple |
|--------------------------|-------------|----------|-----------|---------|------------|
| @T3primaryColor          | #546A16     |          |           |         |            |
| @T3secondaryColor        | #99CAE3     |          |           |         |            |
|                          |             |          |           |         |            |
| @linkColor               | #757575     | #2291F2  | #2291F2   | #2291F2 | #2291F2    |
| @linkColorHover          | #357AB6     | #C9E3EE  | #C9E3EE   | #C9E3EE | #C9E3EE    |
|                          |             |          |           |         |            |
| @headingsColor           | #B64235     | #004F88  | #B64235   | #2D679A | #546A16    |
|                          |             |          |           |         |            |
| @dropdownLinkColor       |             |          |           |         |            |
| @dropdownLinkColorHover  |             |          |           |         |            |
| @dropdownBackgroundHover |             |          |           |         |            |
| Modules                                                                              |
| @accordionLinkColor      | @white      | #FFFFFF  | #FFFFFF   | #FFFFFF | #FFFFFF    |
| @accordionBaseColor      | #546A16     | #2D679A  | #546A16   | #BB3215 | #5C1463    |
| @accordionHoverColor     | #2D679A     | #546A16  | #2D679A   | #546A16 | #546A16    |
| @accordionActiveColor    | #2D679A     | #546A16  | #2D679A   | #546A16 | #546A16    |
| @accordionListColor      | #A6B281     | #B0C5D8  | #A6B281   | #EFBDAA | #D5B7E2    |
|                          |             |          |           |         |            |
| @moduleTitleFontColor    | @white      | #FFFFFF  | #FFFFFF   | #FFFFFF | #FFFFFF    |
| @moduleTitleBackground   | #AF3F33     | #2D679A  | #AF3F33   | #B74C28 | #D5B7E2    |
|                          |             |          |           |         |            |
| @linkButtonTextColor     | @white      | #FFFFFF  | #FFFFFF   | #FFFFFF | #FFFFFF    |
| @linkButtonLinkColor     | #2D679A     | #546A16  | #546A16   | #EF9729 | #672B75    |
| @linkButtonBaseColor     | #2D679A     | #546A16  | #546A16   | #EF9729 | #672B75    |
| @linkButtonHoverColor    | #C9E3EE     | #A6B281  | #A6B281   | #F5C386 | #D6C7E6    |
| @linkButtonBorderColor   | #2D679A     | #546A16  | #546A16   | #EF9729 | #672B75    |
|                          |             |          |           |         |            |
| @formLabelFontColor      | #546A16     | #2D679A  | #546A16   |         | #5C1463    |
| @formInputFontColor      | #546A16     | #2D679A  | #546A16   | #2D679A | #5C1463    |
| @formInputBorderColor    | #546A16     | #2D679A  | #546A16   | #546A16 | #5C1463    |
| @formInputBackground     | #F5FBFD     | #F8FCFF  | #F8FCFF   | #F8FCFF | #F8FCFF    |
|                          |             |          |           |         |            |
| @contentBorderColor      |             | #B0C4CD  |           | #FF860C | #D5B7E2    |