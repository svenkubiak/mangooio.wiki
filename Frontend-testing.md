For frontend testing mangoo I/O uses [FluentLenium](https://github.com/FluentLenium/FluentLenium). Here is an example of how a FluentLenium test might look like.

```java
package mangoo.controllers;

import static org.junit.Assert.assertTrue;
import io.mangoo.testing.MangooUnit;

import org.junit.Test;

public class FluentTest extends MangooFluent {

    @Test
    public void title_of_bing_should_contain_search_query_name() {
        goTo("http://www.bing.com");
        fill("#sb_form_q").with("FluentLenium");
        submit("#sb_form_go");
        assertTrue(title().contains("FluentLenium"));
    }
}
```



