=== X-T9 ===
Contributors: kurudrive,vektor-inc,una9,sysbird,mtdkei,yukinobu
Tested up to: 7.2
Requires PHP: 8.2
Stable tag: 1.44.0
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

== Description ==
The X-T9 is designed on the premise of full site editing function, and the user can flexibly customize the header, footer, etc. This theme is mainly intended for use on business sites.

GitHub : https://github.com/vektor-inc/x-t9

== Changelog ==

= 1.44.0 =
[ New Feature ] Added a text shadow preset ( Readability ) that keeps text legible over photos by automatically using a white or black shadow depending on the text color (WordPress 7.2 or later)
[ Spec Change ][ Separator Block ] Changed the default appearance of the Wide Line style to a 1px line in the Border Normal color when no color is selected

= 1.43.0 =
[ Spec Change ] Updated the PHP version requirement to 8.2 or higher and tested up to WordPress 7.2 (Requires PHP: 7.4 → 8.2, Tested up to: 7.0 → 7.2)

= 1.42.3 =
[ Design Bug Fix ][ WooCommerce ] Fixed the product image zoom overlay (PhotoSwipe) appearing behind the fixed header, which made its close button unclickable
[ Design Bug Fix ][ WooCommerce ] Fixed the My Account navigation menu staying at the desktop sidebar width and touching the content below it with no spacing on screens 768px and narrower, making it look cramped instead of following WooCommerce's full-width mobile layout

= 1.42.2 =
[ Spec Change ] Excluded development-only dependencies from the distributed theme package
[ Design Bug Fix ] Fixed in-page link jumps (e.g. from the Table of Contents block) and keyboard focus landing behind a fixed, sticky, or scroll-triggered header, by having scroll-margin-block-start track the real header height instead of a hardcoded 85px value
[ Design Bug Fix ] Fixed the scroll position being offset by 85px even on pages with no overlapping header, and the offset remaining while a scroll-triggered header is off screen
[ Design Bug Fix ][ Snow Monkey Forms ] Fixed the top of the form being hidden behind the header after a screen transition when using a sticky or scroll-triggered header, by extending the scroll offset to those patterns in addition to the always-fixed header

= 1.42.1 =
[ Bug Fix ][ Snow Monkey Forms ] Fixed an issue where the fixed-header scroll offset script was missing from the distributed theme package, causing a PHP warning and leaving the scroll position uncorrected

= 1.42.0 =
[ Spec Change ] Changed the Sass breakpoint variables to a max-value-only set ( $xs-max / $sm-max / $md-max / $lg-max / $xl-max ) and rewrote the related media queries using range syntax ( width <= / > ) instead of min-width / max-width, aligning boundary handling with the WordPress standard
[ Spec Change ] Set the breakpoints of the block editor's responsive styles ( Mobile / Tablet ) to 576px / 992px
[ Design Bug Fix ][ Snow Monkey Forms ] Fixed an issue where, when using a fixed header pattern (is-position-fixed), the top of the form was hidden behind the header after a Snow Monkey Forms screen transition (confirm/complete/back)

= 1.41.7 =
[ Bug Fix ] Fixed PHP warning recorded when accessing an archive of an unregistered post type on PHP 8.0 or later
[ Bug Fix ] Worked around a WordPress core bug (7.0+) that caused headings using fluid typography to render at a fixed font size instead of the theme's fluid clamp() value when a block's Additional CSS was used

= 1.41.6 =
[ Other ] Change screenshot file

= 1.41.4 =
[ Design Bug Fix ][ Snow Monkey Forms ] Fixed form labels and input fields becoming invisible ( white text on white background ) in both the editor and front end when a dark palette such as BG Black is selected

= 1.41.3 =
[ Design Bug Fix ][ Navigation Block ] Fixed an issue where horizontal navigation styles ( submenu font size, item padding, and submenu background ) were not applied on initial placement because the .is-horizontal class is absent by default
[ Design Bug Fix ][ Navigation Block ] Fixed an issue where the submenu dropdown icon dropped below the menu text on hover when using the active-border-bottom additional class style

= 1.41.2 =
[ Design Bug Fix ] Removed the text-light class from post titles in block patterns so the font weight set in the editor is no longer overridden by its font-weight: lighter !important

= 1.41.1 =
[ Spec Change ] Fine-tuned the spacing, column widths, and colors of the post list block patterns
[ Spec Change ][ Query Loop Block ] Removed the site-specific queryId from Query Loop patterns so it is no longer included in the distributed patterns

= 1.41.0 =
[ Spec Change ][ Navigation Block ] Reworked dark-background color handling so links, text, and divider lines stay readable when a footer or other wrapper uses a dark background color
[ New Feature ] Added block patterns ( Service Point, Service Flow, Pricing Plans, PR Contents, post list, and Query Loop patterns ) along with new "Post List Section", "Flow", and "Pricing" pattern categories
[ Design Bug Fix ] Fixed an issue where footer patterns did not span the full width when pasted into the post content area
[ Design Bug Fix ][ Navigation Block ] Fixed an issue where the horizontal padding of text-inline style navigation items was lost ( restored on both the front-end and in the editor )
[ Spec Change ] Added a hover underline to post titles and the Read More button within the Query Loop block, and removed the top margin of post titles
[ Spec Change ] Moved block patterns to the WordPress standard /patterns directory so they are auto-registered by core ( previously registered via register_block_pattern() from /inc/patterns )
[ Spec Change ] Show only the theme's own block patterns in the block inserter by disabling the core bundled patterns and the WordPress.org remote pattern directory
[ Bug Fix ] Fixed a fatal error that could occur in child themes created from older versions, by removing the legacy pattern registration hook that tried to require deleted pattern files
[ Design Bug Fix ] Fixed an issue where patterns using Position: Fixed were not displayed in the editor pattern preview
[ Design Bug Fix ] Fixed an issue where the border color of VK Blocks solid-fill buttons was incorrectly set to the primary color when a non-primary color was selected
[ Design Bug Fix ] Fixed an issue where the text and border color of VK Blocks outline-style buttons turned white when a non-primary color was selected, which occurred when VK Blocks Pro split loading was enabled

= 1.40.0 =
[ New Feature ] Added support for the text columns feature introduced in WordPress 7.0
[ Bug Fix ][ Navigation Block ] Fixed an issue where high CSS specificity of submenu styles affected customization

= 1.39.2 =
[ Specification Change ] Updated WordPress version requirement to 7.0 or higher (Requires at least: 6.5 → 7.0, Tested up to: 6.9 → 7.0)

= 1.39.1 =
[ Design Bug Fix ][ Navigation Block ] Fixed an issue where overlay navigation items were displayed with x-small font size by limiting x-small font size to horizontal navigation submenu items only

= 1.39.0 =
[ New Feature ] Added "Navigation Overlay" template part area and a default overlay pattern for full-screen navigation
[ Bug Fix ][ Navigation Block ] Fixed display issues on WordPress 7.0 ( updated selectors to handle the new submenu toggle button markup, cancelled the unwanted gap on always-open submenus, and adjusted padding for "Open on click" in the editor )
[ Design Bug Fix ] Fixed an issue where buttons with a background color lost their padding ( excluded .wp-element-button from the .has-background padding reset )
[ Specification Change ] Show font family, font size, appearance ( style / weight ), line height, and letter spacing typography controls by default in the editor inspector for blocks that support typography ( previously hidden behind the three-dot menu ); applied via supports.typography.__experimentalDefaultControls in the block_type_metadata filter
[ New Feature ][ Group Block ] Enabled the core "Position: Fixed" option for the Group block ( supports.position.fixed via block_type_metadata filter + settings.position.fixed in theme.json, with frontend / editor CSS for is-position-fixed )
[ Specification Change ][ Group Block ] Renamed the existing "Fixed header" block style label to "Header: Scrolled" ( internal name "scrolled-header-fixed" is kept for backward compatibility )
[ Bug Fix ] Fixed a console TypeError ( Cannot read properties of undefined (reading 'offsetHeight') ) on pages without a header tag, which prevented the scroll-related script from running
[ New Feature ] Added "Sticky | Logo --- Nav - Contact" header pattern with position: sticky support
[ New Feature ] Added "Fixed Trans | Logo -- Nav - Contact" header pattern with a fixed transparent header layout
[ New Feature ] Added "Transparent Header and Hero Area" header pattern combining a fixed transparent header with a full-height cover hero area

= 1.38.0 =
[ Bug Fix ] Fixed binary files (images, fonts, etc.) being corrupted during dist process
[ Specification Change ] Added styling for WooCommerce MyAccount, Cart, and Checkout pages
[ Dev Environment ] Added plugin-support/woocommerce/_scss to npm run watch targets so that woo.scss changes are detected
[ Bug Fix ] Fixed an issue where the select arrow was displayed twice on Snow Monkey Forms select boxes
[ Dev Environment ] Removed unreachable "&& npm run dist" from the watch script since webpack --watch never exits

= 1.37.4 =
[ Specification Change / Bug fix ] Replaced clamp string values with fluid object format ( min/max ) for all font sizes except tiny in theme.json typography settings
[ Specification Change ] Removed hardcoded clamp() override for --wp--preset--font-size--huge in _variables_wp660.scss that was a workaround for a WordPress bug
[ Dev ] Excluded the docs directory from the dist task.

 1.37.3
[ Bug fix ] Fixed a layout issue in the editor when not using an iframe.

1.37.2
[ Bug fix ] Fixed an issue where there was no padding on the left and right sides of the content width within the cover block when the screen was narrower than the content width.
[ Bug fix ] Since placing 'wide' inside 'is-layout-flow' (which is normally not allowed) causes it to align to the left, an 'auto' specification was added.

1.37.1
[ Bug fix ] Fixed a layout issue that occurred under certain conditions in the Outer block ( VK Blocks Pro ).

1.37.0
[ Other ][ Accordion ] Design adjustments for the accordion block introduced in WordPress 6.9
[ Bug fix ] Fixed an issue where the typography line-height and appearance settings specified in Global Styles were not applied
[ Bug fix ][ Navigation ] Fixed an issue where font size settings did not take effect in the Site Editor
[ Bug fix ][ Submenu item ] Fixed an issue where theme spacing settings were overridden by those in WordPress 6.9
[ Bug fix ][ Submenu item ] Fixed an issue where font size settings from the Site Editor were not applied

1.36.2
[ Bug fix ] Fixed an issue where the layout would break on mobile devices when 'Half Content Width' was specified in VK Blocks from version 1.36.0.

1.36.1
[ Bug fix ] Fixed an issue where inputted text was hard to see against a dark background.

1.36.0
[ Specification Change / Bug fix ] Fixed an issue where the layout would break when a custom content size was specified.
[ Specification Change / Bug fix ] Add a style to input[type='submit'] because the submit button becomes invisible against a black background.
[ Other ] Prevent automatic text zooming on iPhone browsers

1.35.2
[ Bug fix ] Adjusted z-index to prevent header from being hidden behind footer
[ Bug fix ] add .text-danger class fallback color

1.35.1
[ Bug fix ] Fixed an issue where the mobile menu border color did not match the icon color.

1.35.0
[ Specification Change ] Add a z-index to prevent the header from being hidden behind the hero area.
[ Specification Change ] Add Utility CSS class ( .form-block , .text-danger )
[ Specification Change ] CSS design adjustments related to forms

1.34.6
[ Specification Change ] Apply primary color VK Blocks button hover color.
[ Specification Change ] Changed buttons so that the same color as the primary hover is applied to :active and :focus states.
[ Bug fix ] Prevented header menu from going under the footer.

1.34.5
[ Bug fix ] Fix default query in index /home / search ( If loading from a pattern automatically turns it into a custom query, then change it to writing directly to the template file instead. )

1.34.4
[ Specification Change ] add layout constrained to the 2-col templates

1.34.3
[ Bug fix ] Fixed a layout issue

1.34.2
[ Bug fix ] Fixed an issue where the layout would break on Windows devices depending on the nesting state of blocks.
[ Bug fix ] Fix an issue where an alignwide element placed directly under post content with a specified content width is not centered properly.

1.34.1
[ Specification Change ][ Navigation ] Changed the footer mobile menu toggle to use the "Menu" icon.
[ Bug fix ] Fix an issue where the footer menu, when displayed as a modal, gets hidden underneath the header.

1.34.0
[ Specification Change ][ Color palette ] Add color palette and Complementary color
[ Specification Change ][ Color palette ] Add color palette Foresty
[ Specification Change ][ Layout ]Readjust the CSS for layout width settings
[ Specification Change ] Abolished the loop-archive template
[ Specification Change ][ Typography ] Add XXX Huge / XX Huge / X Huge Size / Change mobile font size
[ Specification Change ][ Typography ] Add Serif font and Serif font preset
[ Specification Change ][ Navigation ] Text alignment is no longer affected by the navigation block's alignment setting. Previously, text alignment would follow the block's position, but this behavior has been disabled. / For horizontally aligned navigation blocks, only the first-level items are now center-aligned.
[ Specification Change ][ Navigation ] Changed the mobile menu toggle to use the "Menu" icon.
[ Specification Change ][ Search button ] Add nowrap and padding tuning
[ Specification Change ] Social media links in the header and footer block patterns now open in a separate tab by default.
[ Specification Change ] Make adjustments to the CSS of the core/post-terms block.
[ Specification Change ][ Post subcontent Pattern ] Change to vertical align top.
[ Bug fix ][ Header Pattern ] Fixed an issue where there was no top margin above the mobile menu toggle button.
[ Bug fix ] Fix unintentional br and indent in the page header of the home template
[ Bug fix ] To prevent the footer and header from overlapping, I changed the z-index of the footer from 9999 to 9998.
[ Other ] Change theme screenshot
[ Other ] Update anchor link CSS

1.33.0
[ Bug fix ] Fix an issue where scrolling to an anchor link caused the target content to be hidden behind the sticky header.
[ Bug fix ] Adjust overflow-x for body when navigation modal menu is open to fix page anchor link navigation.

1.32.0
[ Other ][ 6.8 ] Fix current menu ancestor CSS class application for Navigation Block in WP6.8.
[ Other ][ 6.8 ] The description display process was set to run on versions earlier than 6.8, but it was also running on 6.8 RC. Therefore, it has been modified so that it no longer runs on 6.8 RC.

1.31.1
[ Bug fix ] Fix an issue where image block align center dosen't work when put into the slider item block.

1.31.0
[ Other ] Cope with menu item description HTML
[ Specification Change / Bug fix ] Add z-index:9999 to footer.wp-block-template-part
[ Specification Change /  Design Tuning ] Removed margin tuning of Icon Block of the VK Blocks.

1.30.0
[ Specification Change ] Update theme.json to V3
[ Specification Change ] Add styles setting in syles json

1.29.0
[ Specification Change ( Redesign ) ][ Navigation ] Refactoring the design of the navigation block.
[ Bug fix ] Fixed an issue with full-width processing in the editor.

1.28.1
[ Other ] Rollback to 1.27.1

1.28.0
[ Specification Change ] Some measurement units have been removed.
[ Design Bug Fix ] Fix an issue where the CSS is not applied when the navigation is set to always display.
[ Design Bug Fix ] Add margin to pagination previous and next buttons.

1.27.1
[ Design Bug Fix ] Fixed an issue where constrained blocks were misaligned inside full-width blocks.
[ Design Bug Fix ][ navigation ] Adjusted to override the WordPress core CSS of wp-block-navigation__submenu-container when the .has-vk-color-primary-background-color class is assigned. (for VK pattern library)

1.27.0
[ Specification Change ] Added support for the "Writing Mode" option in Typography settings for WordPress 6.7.

1.26.6
[ Bug Fix ] Fixed an issue where the wide block was aligned to the left within the full-width cover block.
[ Bug fix ] Avoiding translation errors in WordPress 6.7

1.26.5
[ Design Bug Fix ][ WooCommerce ] Fixed an issue where the number was not displayed in the WooCommerce quantity input field.

1.26.4
[ Design Bug Fix ][ button ] Fixed an issue where has-vk-color-primary-color was not applied to the outline of core buttons.

1.26.3
[ Design Bug Fix ] Add css for woocommerce plugin support
[ Design Bug Fix ][ button ]Fixed the button text color to not become white when hovering under certain settings

1.26.2
[ Design Bug Fix ] First aid for an issue where the value of --wp--preset--font-size--huge defined in theme.json is being overwritten by WordPress

1.26.1
[ Design Bug Fix ] Fixed the width of the post title on the edit screen

1.26.0
[ Other ][ 6.6 ] Accommodate width adjustment on WordPress 6.6 edit screen
[ Design Bug Fix ] Editor:Fix outline background of button style in WP6.6.

1.25.0
[ Other ][ 6.6 ] Fix readmore and pagenation button text color
[ Other ][ 6.6 ] Fix scrolled header
[ Design Tuning ] Add styles to inline kbd block.
[ Bug fix ] Fix the display when vertically aligned in the center and right aligned.

1.24.1
[ Specifiction Change ] Add spacer block style XXL

1.24.0
[ Design Bug fix ] Rollback deleted p tag margin-bottom 1.23.0 / Delete margin-bottom in case of only next block is spacer.
[ Specifiction Change ]
 --wp--custom--content-size--normal -> --wp--custom--width--content
 --wp--custom--layout--sidebar -> --wp--custom--width--sidebar
[ Design Bug fix ] Fixed a width issue on the edit screen.
[ Design Tuning ] Add size option xxl.

1.23.0
[ Specification Change ] Remove the bottom margin from the p tag.

1.22.1
[ Design Bug fix ] Fix Description -- SNS / Logo -- Nav - Contact pattern alignment

1.22.0
[ Specification Change ] Delete theme name from templates.
[ Specification Change ] Change the twitter icon to X
[ Design Bug fix ] Fixed padding being added when the submenu has background.

1.21.1
[ Design Bug fix ][ 6.5 ] Fixed an issue that prevented editing of the fixed header area in WordPress 6.5.

1.21.0
[ Specification Change ][ 6.5 ] Attend to aspectRatio
[ Specification Change ][ 6.5 ] Attend to backgroundSize
[ Specification Change ][ 6.5 ] Allow using CSS level 4 viewport-relative units
[ Design Bug fix ][ 6.5 ] Fix the width being wrong when setting to alignwide in editor
[ Design Bug fix ] Fix indented li > ul margin in list__block
[ Design Bug fix ] Addressed inability to change sidebar h4 design in individual posts
[ Design Bug fix ] Fix column block gap setting not taking effect in individual posts
[ Design Bug fix ]Editor: Fixed incorrect placement when vk_gridcolcard_item_body has .is-layout-constrained.

1.20.0
[ Specification Change ] TGM load from composer

1.19.1
[ Bug Fix ] Security update

1.19.0
[ Specification Change ] Change the style specification of the 'site-title' block from a CSS file to theme.json.
[ Specification Change ] Add style border radius 0 to .card
[ Specification Change ] Add nowrap CSS specification to post date block.
[ Translation ready ] button on featured-post-list
[ Bug Fix ] Fixed a bug where the submenu's background color and text color were not being applied.

1.18.0
[ Specification Change ] Added support for the background image feature in Group blocks, introduced in WordPress 6.4.

1.17.1
[ Bug fix ] Fix font size x-small

1.17.0
[ Specification Change ] Deactive typography fruid
[ Design Tuning ] Delete underline from post term block
[ Design Tuning ][ Header pattern ] Logo --- Nav --- Contact

1.16.8
[ Bug fix ] Fix spacer block recovery ( Template )

1.16.7
[ Bug fix ] Fix spacer block recovery ( Pattern )

1.16.6
[ Design Tuning ] Delete VK Breadcrumb top margin
[ Design Tuning ] Delete sidebar h4 a text underline
[ Design Tuning ] wp-block-post-author__avatar margin

1.16.5
[ Design Tuning ][ VK Blocks icon ] Margin tuning of Icon Block of the VK Blocks

1.16.4
[ Design Bug fix ] Fix(reset) navigation block gap on edit screen

1.16.3
[ Design Bug fix ] submenu loses to fix header in the edit screen

1.16.2
[ Design Tuning ] Delete unnecessary class on footer nav

1.16.1
[ Design Tuning ] Delete sidebar non intentional spacer

1.16.0
[ Design tuning ] Padding tuning of sidebar heading
[ Specification Change ] Custom style CSS file name

1.15.4
[ Bug fix ] header pattern bug fix

1.15.3
[ Bug fix ] header pattern bug fix

1.15.2
[ Bug fix ] Fix CSS for VK Blocks Page list from ancestors CSS from ver 1.12.0

1.15.1
[ Bug fix ] Fix Header fix not work since 1.14.0

1.15.0
[ Specification Change ] Change pattern category

1.14.0
[ Specification Change ] Change sidebar tag cloud max font size 1.25 -> 0.85
[ Design Tuning ] Header pattern update
[ Bug fix ] Fix not intend horizontal scrollbar display
[ Bug fix ] Fix content width control
[ Bug fix ] Add restriction to alignfull and alignwide that in the columns block of has sidebar

1.13.0
[ Specification Change ] Font size system

1.12.0
[ Specification Change ] Font size system
[ Design Tuning ] Add styles when displaying child level menu pages in the navigation block.
[ Specification Change ] Change list style selector for side navigation

1.11.0
[ Add ] Add Search Result Template
[ Design Tuning ] Add styles to inline code block.
[ Design Tuning ] Tag cloud Block
[ Design Bug Fix ] Fixed the CSS that affect not intentional to Post List Block

1.10.0
[ Specification Change ][ page-header ] add container width group to wrap

1.9.0
[ Specification Change ][ theme.json ] add specify min-height 0 to cover block
[ Desin Tuning ] Cope with VK Blocks Button color and core button hover color
[ Desin Tuning ] Specify the select box max width
[ Desin Tuning ] Cope with VK Blocks Pro Table of Contents Block
[ Bug fix ] Mobile menu button position right

1.8.2
[ Design Bug Fix ] Cope with VK Blocks Pro Card Layout title link under line

1.8.1
[ Design Bug Fix ] Cope with VK Blocks Button hover color and post list title underline

1.8.0
[ Specification Change ] Change button outline border width 2px -> 1px

1.7.0
[ Design Specification Change ] Change main layout gap XL -> L
[ Specification Change ] Cope with position sticky ( WordPress 6.2 )
[ Other ] Apply is-style-scrolled-header class to header

1.6.0
[ Design Specification Change ] Button border-radius 0.2rem -> 0.1rem
[ Design Tuning ] Delete margin-top from next element of Cover and Group Block.
[ Design Tuning ] Cope with Dark bg color about image caption text color.
[ Bug fix ] Fix sidebar tag cloud Block not specified post_tag.

1.5.0
[ Design Tuning ] Update Header Pattern
[ Specification Change ] Add content constrained to 1 column template ( cope with 6.2 )

1.4.0
[ Design Tuning ] Update Header Pattern

1.3.5
[ Design Tuning ] Delete heading margin bottom

1.3.4
[ Bug fix ] Fix custom HTML block iframe preview don't display on editor screen.

1.3.3
[ Design Tuning ] margin tuning

1.3.2
[ Design Tuning ] Font scale and margin

1.3.1
[ Bug fix ] Fix font size

1.3.0
[ Specification Change ] Change Font scale system

1.2.13
[ Bug fix ] Fix Header logo size not reflected.
[ Bug fix ] Delete not intentional border on edit screen.

1.2.12
[ Bug fix ] Fix body padding on edit screen.

1.2.11
[ Design Tuning ] Form subumit and side bar menu active class

1.2.10
[ Bug fix ] Fix The image protrudes

1.2.9
[ Bug fix ] Fix full width and wide and edit screen.

1.2.8
[ Bug fix ] Fix full width and wide and edit screen.

1.2.7
[ Bug fix ] Fix full width and wide and edit screen.

1.2.6
[ Bug fix ] Cope with feature image aspect bug on a lot of title text in quely pattern image small

1.2.5
[ Specification Change / Bug fix ] built in Post template
[ Design tuning ] HTML Site Map Block
[ Design tuning ] Header pattern

1.2.4
[ Design tuning ] Tuning typography margin

1.2.3
[ Update Pattern ] Add tag Cloud block to sidebar
[ Design tuning ] Reset Browser User agent margin
[ Design tuning ][ Archive Blcok ] Add width 100% to select tag

1.2.2
[ Other ] Translation adjustment

1.2.1
[ Other ] Translation adjustment

1.2.0
[ Specification Change ] Color specify of theme.json
[ Specification Change ] Delete site logo width specification from CSS
[ Specification Change ] Sidebar post comvert to pattern

1.1.1
[ Other ] Translation adjustment

1.1.0
[ Specification Change ] Adapt the margin system to VK Blocks
[ Specification Change ] Change back h4 design and add design from css

1.0.11
[ Bug fix ] Adjustment css margin-block-start
[ Bug fix ] Adjustment css width behavior on editor screen.

1.0.10
[ Bug fix ] Fix VK Blocks Pro Slider Block alignfull

1.0.9
[ Other ] Translation adjustment

1.0.8
[ Other ] Translation adjustment

1.0.7
[ Pattern Update ] Some pattern tuning update

1.0.6
[ Pattern Update ] Columns Menu Section Back ground tuning

1.0.5
[ Other ] Translation adjustment

1.0.4
[ Other ] Change ( set back ) Default Header Layout

1.0.3
[ Other ] Translation adjustment

1.0.2
[ Other ] Translation adjustment

1.0.1
[ Specification Change ] Change pattern name
[ Specification Change ] Add header fixed group style

1.0.0
[ Add Theme Style ] Sweet
[ Add Pattern ] Sidebar Layout
[ Specification Change ] Add button radius
[ Specification Change ] Convert Page header to template-parts
[ Specification Change ][ Styles ] Add H4 Design from theme.json
[ Specification Change ][ Styles ] Delete "Vertical text list"
[ Specification Change ][ Styles ] Change color palette
[ Specification Change ][ 6.1 ] Cope with settings.spacing.spacingSizes

0.14.0
[ Add Template ] Add Single 1column template
[ Bug fix ] Cope with child theme load template part
[ Design Bug fix ] Fix subnavigation text color

0.13.0
[ Specification Change ] Update Header Pattern name

0.12.3
[ Pattern update ] Column Menu Section
[ Design Bug fix ] Fix default navigation design css

0.12.2
[ Bug fix ] Fix theme json color confrict

0.12.1
[ Bug fix ] Footer bottom sticky
[ Editor Design tuning ] Editor screen css tuning

0.12.0
[ Add Block Pattern ] Add Header Logo Nav Center
[ Add Block Pattern ] Add Header Logo Nav Contact side by side Wide
[ Add Block Pattern ] Add Header Logo Nav Contact flex between wide
[ Add Block Pattern ] Add Footer BG Secondary Logo Nav Float
[ Add Block Pattern ] Add Footer BG Secondary Center Nav pattern
[ Add Block Pattern ] Add Footer BG Secondary 3colmun pattern
[ Add Block Pattern ] Add Footer BG Secondary pattern
[ Add fonts ] Add Source Serif Pro
[ Specification Change ] Change Block style name
[ Specification Change ] Change Template Name(Label)

0.11.0
[ Add Template ] Add Page 2column template

0.10.0
[ Add Block Template ] Add Footer 3colmun template
[ Add Block Style ] Column Layout / Spacer / Navigation
[ Add Block Style ][ navigation ] Vertical with hr / Vertical text list
[ Specification Change ] text-bright -> text-secondary / text-dark-darkbg -> text-secondary-darkbg
[ Specification Change ] Change Post template 2 column
[ Specification Change ] Add Spacer common style and template update
[ Specification Change ] Comvert to loop template
[ Design Tuning ] Add form css ( input / select / textarea )
[ Design Tuning ] Add Table Border CSS
[ Design Tuning ] Add dashed border to Spacer on editor screen
[ Design Tuning ] Add iframe max-width 100%
[ Design Tuning ] Delete margin-top from next element of spacer block
[ Design Tuning ] Delete margin-top from first-child heading
[ Design Tuning ] Add Bootstrap and ExUnit Override css
[ Design Tuning ] Add Footer top border (primary color)
[ Bug fix ] Cope with All in One SEO PHP Notice
[ Bug fix ] Fix Editor screen padding
[ Bug fix ] Fix Footer pattern name

0.9.1
[ Design Improvement ][ table ] thead th specify to center
[ Design bug fix ] Header Fixed admin bar logout margin

0.9.0
[ Design Improvement ] Footer bottom sticky

0.8.0
[ Add function ] Header fixed
[ Specification Change ] Abolished border light color

0.7.0
[ Design Improvement ] Header pattern update
[ Design Improvement ] Footer add .nav--text-inline
[ Design Improvement ] Global nav accessibility improvement

0.6.1
[ Design Bug fix ] Global Menu item padding

0.6.0
[ Design Improvement ] Add global nav active class ( .nav--active-border-bottom )

0.5.0
[ Design Bug fix ] Global Menu item margin
[ Design Bug fix ] Add box-sizing
[ Design Bug fix ] Fix button padding

0.4.1
[ Design Bug fix ] The image sticks out

0.4.0
[ Add ] Add tgm
[ Design Bug fix ] Header button margin tuning
[ Design Bug fix ] Fix header logo aspect

0.3.1
[ Design Bug fix ] Header button margin tuning

0.3.0
[ Specification Change ] Margin tuning

0.2.4
[ Design tuning ] Footer design tuning

0.2.3
[ Fix ] Fix post template recovery

0.2.2
[ Design bug fix ] Fix page header padding

0.2.1
[ Design bug fix ] Fix post list width corruption

0.2.0
[ Design tuning ] Fix content width process

0.1.1
[ Design tuning ] Fix h1 margin-top since 0.1.0

0.1.0
[ Design tuning ] Typography and so on

0.0.6
[ Design tuning ] change navigation margin	b936bd9	kurudrive <kurudrive@gmail.com>	2022/02/20 10:06
[ Bug fix ] fix image Overhang	a4c9892	kurudrive <kurudrive@gmail.com>	2022/02/20 10:03

0.0.5
[ Fix ][ Patterns ] Fix guidline violation

0.0.4
[ Other ] Change screen shot

0.0.3
[ Other ] Change screen shot
[ Specification Change ][ Patterns ][ Header ][ Change default header ] Change type to using text site title
[ Specification Change ] Abolished starter content and changed to front-page.php processing

0.0.2
[ Other ] Change screen shot

0.0.1
[ Other ] Released

== Copyright ==

X-T9 WordPress theme, Copyright (C) 2022 Vektor,Inc.
X-T9 WordPress theme is licensed under the GPL.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

Source Serif Font
Copyright 2014-2021 Adobe (http://www.adobe.com/)
License: SIL Open Font License, 1.1, https://opensource.org/licenses/OFL-1.1
Source: https://github.com/adobe-fonts/source-serif

Block Pattern Images:

All photos were taken by Vektor,Inc.
