TABLE OF CONTENTS:

- [Flexbox: flex-center-left() <a name="flex_center_left"></a>](#flexbox-flex-center-left-)
- [Flexbox: flex-center() <a name="flex_center"></a>](#flexbox-flex-center-)
- [Flexbox: flex-center-right() <a name="flex_center_right"></a>](#flexbox-flex-center-right-)

## Flexbox: flex-center-left() <a name="flex_center_left"></a>

   The <span style="color:red; font-style:italic; font-weight:bold;">flex-center-left</span> file consist of 3 mixins: <span style="font-style:italic; font-weight:bold;">\$flex-center-left-top</span>, <span style="font-style:italic; font-weight:bold;">\$flex-center-left-center</span> and <span style="font-style:italic; font-weight:bold;">\$flex-center-left-bottom</span>. These mixins will set up the following CSS properties: display, justify-content and align-items. Examples of usage:

   * Setting up width to 100px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-left-center();</pre>
      </span>
   * Setting up width to 0px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-left-center();</pre>
      </span>
   * Setting up height to 100px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-left-bottom();</pre>
      </span>
## Flexbox: flex-center() <a name="flex_center"></a>

   The <span style="color:red; font-style:italic; font-weight:bold;">flex-center</span> file consist of 3 mixins: <span style="font-style:italic; font-weight:bold;">\$flex-center-top</span>, <span style="font-style:italic; font-weight:bold;">\$flex-center-center</span> and <span style="font-style:italic; font-weight:bold;">\$flex-center-bottom</span>. These mixins will set up the following CSS properties: display, justify-content and align-items. Examples of usage:

   * Setting up width to 100px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-top();</pre>
      </span>
   * Setting up width to 0px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-left();</pre>
      </span>
   * Setting up height to 100px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-bottom();</pre>
      </span>
## Flexbox: flex-center-right() <a name="flex_center_right"></a>

   The <span style="color:red; font-style:italic; font-weight:bold;">flex-center-right</span> file consist of 3 mixins: <span style="font-style:italic; font-weight:bold;">\$flex-center-right-top</span>, <span style="font-style:italic; font-weight:bold;">\$flex-center-right-center</span> and <span style="font-style:italic; font-weight:bold;">\$flex-center-right-bottom</span>. These mixins will set up the following CSS properties: display, justify-content and align-items. Examples of usage:

   * Setting up width to 100px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-right-center();</pre>
      </span>
   * Setting up width to 0px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-right-center();</pre>
      </span>
   * Setting up height to 100px:
      <span style="color:red; font-weight:bold;">
         <pre>@include flex-center-right-bottom();</pre>
      </span>