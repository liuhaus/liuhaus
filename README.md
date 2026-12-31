## Elias Liu

I'm interested in distributed storage and query engines. Outside work, I build small web tools and experiment with interactive interfaces.

### Selected contributions

- [**Vector · Faster configuration loading**](https://github.com/vectordotdev/vector/pull/27648)

  Vector checked every possible output for a match even when an input specified a component ID. I skipped wildcard matching for those inputs. In a synthetic benchmark with 4,000 components, configuration build time fell from 2,098 ms to 1,618 ms.

- [**AutoMQ · Deleting large streams in batches**](https://github.com/AutoMQ/automq/pull/3819)

  A single stream deletion could exceed the metadata batch limit and force the controller to step down. I changed the controller to mark the stream for deletion and clean up its object references in smaller batches.
