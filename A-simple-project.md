To use Jasmine with a simple project, just clone the Jasmine core repo. Edit the SpecRunner.html file (located in lib/jasmine-core/example/):

* add your source files as separate `<script>` tags before the Jasmine files to the head element
* add your spec files as separate `<script>` tags after the Jasmine files to the head element

Point your favorite browser to the `SpecRunner.html` file and reload to run your specs.

As you add new files to your project, make sure to add source and spec `<script>` tags.

If you get tired of managing your files manually check out how to use Jasmine in [[A Ruby Project]] (or a project that doesn't mind having Ruby around).