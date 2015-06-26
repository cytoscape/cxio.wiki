## Definitions

### Aspect

An Aspect is the set of all Aspect Elements of the same type found in a CX stream.

### Aspect Fragment

An Aspect Fragment is a subset of the Aspect Elements found in an Aspect.

### Aspect Element

An Aspect Element is a single element of an Aspect. For example, a Edge Aspect Element is an Aspect Element with three data fields: id, source, and target.

## A note about the order of Aspect Fragments

It is important to note that an Aspect can be represented by a collection of Aspect Fragments, where each Aspect Fragment contains a collection of Aspect Elements. Put together, all Aspect Elements in all Aspect Fragments comprise the Aspect. There is no ordering of Aspect Elements within an Aspect Fragment, or of Aspect Fragments within an CX stream. In fact, Aspect Fragments corresponding to different Aspects can be interleaved in a CX stream (e.g., [node 3, node 1], [edge 2], [node 2], [edge 1], …). 

## Representation of Aspect Elements in Java

Each Aspect Element (such as a single node, edge, node attributes) is represented by its own class, implementing the [AspectElement](https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/core/interfaces/AspectElement.java) interface (which currently only enforces one method: `String getAspectName()`). 
Currently, the following Aspect Element implementations exist:
* [CartesianLayoutElement] (https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/aspects/datamodels/CartesianLayoutElement.java)
* [EdgeAttributesElement] (https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/aspects/datamodels/EdgeAttributesElement.java)
* [EdgesElement] (https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/aspects/datamodels/EdgesElement.java)
* [NodeAttributesElement] (https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/aspects/datamodels/NodeAttributesElement.java)
* [NodesElement] (https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/aspects/datamodels/NodesElement.java)


## Writing of Aspect Fragments to an OutputStream

Each AspectElement class has its corresponding FragmentWriter class (e.g. [EdgesFragmentWriter](https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/aspects/writers/EdgesFragmentWriter.java)) implementing [AspectFragmentWriter](https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/core/interfaces/AspectFragmentWriter.java) interface, which enforces a `public write(final List<AspectElement> elements) throws IOException` method. FragmentWriters write to an underlying stream-based Json writer (based on Jackson-FasterXML library). 

FragmentWriters are currently used like this:

    // Creating two EdgesElements and three NodesElements elements as example:
    List<AspectElement> edges_elements = new ArrayList<AspectElement>();
    edges_elements.add(new EdgesElement("edge0", "node0", "node1"));
    edges_elements.add(new EdgesElement("edge1", "node0", "node2"));

    List<AspectElement> nodes_elements = new ArrayList<AspectElement>();
    nodes_elements.add(new NodesElement("node0"));
    nodes_elements.add(new NodesElement("node1"));
    nodes_elements.add(new NodesElement("node2"));

    OutputStream out = new ByteArrayOutputStream();
    CxWriter w = CxWriter.createInstance(out,true); //use "true" to pretty-print

    w.addAspectFragmentWriter(EdgesFragmentWriter.createInstance());
    w.addAspectFragmentWriter(NodesFragmentWriter.createInstance());
    // other FragmentWriters would be added here.

    w.start();
    w.write(edges_elements);
    w.write(nodes_elements);
    w.end();

    System.out.println(out.toString());


## Reading of Aspect Fragments from an InputStream

Each AspectElement has a corresponding AspectFragmentReader which is responsible for converting a CX formatted stream into a list of appropriate AspectElements (a Aspect Fragment). The [AspectFragmentReader](https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/core/interfaces/AspectFragmentReader.java) interface stipulates a `public List<AspectElement> readAspectFragment(final JsonParser jp) throws IOException` method. 

Currently, Aspects can be read like this:

    Set<AspectFragmentReader> readers = new HashSet<>();
    readers.add(EdgesFragmentReader.createInstance());
    readers.add(NodesFragmentReader.createInstance());

    CxReader r = CxReader.createInstance(out.toString(),readers);
    // Using the "out" OutputStream from the example above as input,
    // but input could be a URL, String, File, or InputStream. 

    while (r.hasNext()) {
        List<AspectElement> elements = r.getNext();
        if (!elements.isEmpty()) {
            String aspect_name = elements.get(0).getAspectName();
            // Do something with "elements":
            for (AspectElement element : elements) {
                System.out.println(element.toString());
            }
        }
    }

## A more complete example

A more complete example is available [here](https://github.com/cmzmasek/cxio/blob/master/cxio/src/main/java/org/cxio/examples/Examples.java)


## Anonymous Aspect Elements

Class `AnonymousElement` can be used to represent aspect elements for which no specialized AspectElement class exists.
Essentially, `AnonymousElement` is a wrapper for [ObjectNode](http://fasterxml.github.io/jackson-databind/javadoc/2.0.0/com/fasterxml/jackson/databind/node/ObjectNode.html) from the [FasterXML/jackson project] (https://github.com/FasterXML/jackson).

### Writing of Anonymous Aspect Elements

    // Creating a simple ObjectNode as an example:
    ObjectMapper m = new ObjectMapper();
    ObjectNode anonymous = m.createObjectNode();
    anonymous.put("one", "1");
    anonymous.put("two", "2");
  
    // Creating an AnonymousElement:
    AnonymousElement anonymous_element = new AnonymousElement("anonymous",
                                                              anonymous);

    // Writing AnonymousElement "anonymous_element" to a OutputStream
    // (using default pretty-printing):
    OutputStream out = new ByteArrayOutputStream();
    CxWriter w = CxWriter.createInstance(out, true);

    w.start();
    w.writeAnonymousAspectElement(anonymous_element);
    w.end();

    String cx_json_str = out.toString();
    
    System.out.println(cx_json_str);


### Reading of Anonymous Aspect Elements

Same as for specialized aspect elements, anonymous aspect elements are read in with a CxReader.  

    // By setting the second argument to true, this reader will return
    // anonymous aspect elements:
    CxReader r = CxReader.createInstance(cx_json_str, true);
   
    while (r.hasNext()) {
        List<AspectElement> elements = r.getNext();
        if (!elements.isEmpty()) {
            String aspect_name = elements.get(0).getAspectName();
            // Do something with "elements":
            for (AspectElement element : elements) {
                System.out.println(element.toString());
            }
        }
    }



## Java Doc

Java doc (in progress!) is available here: http://cmzmasek.github.io/cxio/


#Cytoscape Integration

Code: https://github.com/cmzmasek/cx-impl

Documentation: https://github.com/cmzmasek/cx-impl/wiki/Cytoscape-Integration


## Writing a Aspect Fragment Writer

Here is an example, on how to write a Aspect Fragment Writer.
This uses the Edges element as example.

    import java.io.IOException;

    import org.cxio.aspects.datamodels.EdgesElement;
    import org.cxio.core.JsonWriter;
    import org.cxio.core.interfaces.AspectElement;
    import org.cxio.tools.Util;

    public class EdgesFragmentWriter extends AbstractAspectFragmentWriter {

        public static EdgesFragmentWriter createInstance() {
            return new EdgesFragmentWriter();
        }

        private EdgesFragmentWriter() {
        }

        @Override
        public String getAspectName() {
            return EdgesElement.NAME;
        }

        @Override
        protected void writeElement(final AspectElement element,
                                    final JsonWriter w) throws IOException {
            final EdgesElement e = (EdgesElement) element;
            w.writeStartObject();
            final String edge_id = e.getId();
            if (!Util.isEmpty(edge_id)) {
                w.writeStringField(EdgesElement.ID, edge_id);
            }
            w.writeStringField(EdgesElement.SOURCE_NODE_ID, e.getSource());
            w.writeStringField(EdgesElement.TARGET_NODE_ID, e.getTarget());
            w.writeEndObject();
        }
    }


## Writing a Aspect Fragment Reader

### Streaming

    @Override
    public List<AspectElement> readAspectFragment(final JsonParser jp)
    throws IOException {
        JsonToken t = jp.nextToken();
        if (t != JsonToken.START_ARRAY) {
            throw new IOException("malformed cx json in '"
                                 + NodesElement.NODES + "'");
        }
        final List<AspectElement> node_elements = new ArrayList<AspectElement>();
        while (t != JsonToken.END_ARRAY) {
            if (t == JsonToken.START_OBJECT) {
                String id = null;
                while (jp.nextToken() != JsonToken.END_OBJECT) {
                    final String namefield = jp.getCurrentName();
                    jp.nextToken(); // move to value
                    if (NodesElement.ID.equals(namefield)) {
                        id = jp.getText().trim();
                    }
                }
                if (Util.isEmpty(id)) {
                    throw new IOException("malformed cx json: node id missing");
                }
                node_elements.add(new NodesElement(id));
            }
            t = jp.nextToken();
        }
        return node_elements;
    }

### Streaming/Tree Hybrid

    @Override
    public List<AspectElement> readAspectFragment(final JsonParser jp)
    throws IOException {
        final ObjectMapper m = new ObjectMapper();
        JsonToken t = jp.nextToken();
        if (t != JsonToken.START_ARRAY) {
            throw new IOException("malformed cx json in '" 
                                 + NodesElement.NODES + "'");
        }
        final List<AspectElement> node_elements = new ArrayList<AspectElement>();
        while (t != JsonToken.END_ARRAY) {
            if (t == JsonToken.START_OBJECT) {
                final ObjectNode x = m.readTree(jp);
                String id = null;
                if ((x != null) && x.has(NodesElement.ID)) {
                    id = x.get(NodesElement.ID).asText();
                }
                if (Util.isEmpty(id)) {
                    throw new IOException("malformed cx json: node id missing");
                }
                node_elements.add(new NodesElement(id));
            }
            t = jp.nextToken();
        }
        return node_elements;
    }