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

Each Aspect Element (such as a single node, edge, node attributes) is represented by its own class, implementing the [AspectElement](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/AspectElement.java) interface (which currently only enforces one method: `String getAspectName()`). 

## Writing of Aspect Fragments to an OutputStream

Each AspectElement class has its corresponding FragmentWriter class (e.g. [EdgesFragmentWriter](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/EdgesFragmentWriter.java)) implementing [AspectFragmentWriter](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/AspectFragmentWriter.java) interface, which enforces a `public write(final List<AspectElement> elements) throws IOException` method. FragmentWriters write to an underlying stream-based Json writer (based on Jackson-FasterXML library). 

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
    CxWriter w = CxWriter.createInstance(out);

    w.addAspectFragmentWriter(EdgesFragmentWriter.createInstance());
    w.addAspectFragmentWriter(NodesFragmentWriter.createInstance());
    // other FragmentWriters would be added here.

    w.start();
    w.write(edges_elements);
    w.write(nodes_elements);
    w.end();

    System.out.println(out.toString());


## Reading of Aspect Fragments from an InputStream

Each AspectElement has a corresponding AspectFragmentReader which is responsible for converting a CX formatted stream into a list of appropriate AspectElements (a Aspect Fragment). The [AspectFragmentReader](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/AspectFragmentReader.java) interface stipulates a `public List<AspectElement> readAspectFragment(final JsonParser jp) throws IOException` method. 

Currently, Aspects can be read like this:

    Set<AspectFragmentReader> readers = AspectFragmentReaderManager.createInstance().getAvailableAspectFragmentReaders();

    CxReader r = CxReader.createInstance(out.toString(), readers);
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

A more complete example is available [here](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/Examples.java)



#Cytoscape Integration

See: https://github.com/cmzmasek/cx-impl

The cxio Java library for CX serialization and de-serialization is being integrated into Cytoscape as a bundle named "[cx-impl](https://github.com/cmzmasek/cx-impl)".

The two import classes for using the cxio library from within cytscape are:
* [CxNetworkWriterFactory](https://github.com/cmzmasek/cx-impl/blob/master/cx-impl/src/main/java/org/cytoscape/io/internal/cxio/CxNetworkWriterFactory.java)
* [CxNetworkWriter](https://github.com/cmzmasek/cx-impl/blob/master/cx-impl/src/main/java/org/cytoscape/io/internal/cxio/CxNetworkWriter.java)


**Example** on how to serialize a Cytoscape network to a CX formatted Json stream:

    import java.io.ByteArrayOutputStream;
    import java.io.OutputStream;

    import org.cytoscape.io.internal.cxio.CxNetworkWriterFactory;
    import org.cytoscape.io.write.CyWriter;
    import org.cytoscape.model.CyNetwork;
    import org.cytoscape.model.CyNode;
    import org.cytoscape.model.NetworkTestSupport;

    public class Example {

        public void example() throws Exception {
            
            // Creating a simple example network with two nodes and one edge:
            final NetworkTestSupport t = new NetworkTestSupport();
            final CyNetwork n = t.getNetwork();
            final CyNode a = n.addNode();
            final CyNode b = n.addNode();
            n.addEdge(a, b, true);
        
            // Creating the CxNetworkWriterFactory:
            final CxNetworkWriterFactory factory = new CxNetworkWriterFactory();

            // Using a ByteArrayOutputStream as example output stream:
            final OutputStream out = new ByteArrayOutputStream();

            // Using CxNetworkWriterFactory to create a CxNetworkWriter: 
            final CyWriter cx_network_writer = factory.createWriter(out, n);

            // Using the CxNetworkWriter to write network "n" to "out"
            // (TaskMonitor is not being used, thus the argument to "run" is null):
            cx_network_write.run(null);

            // Printing the resting CX Json stream to the screen:
            System.out.println( out.toString() );
        }
    }


### Current issues and limitations

Currently, only nodes and edges are written as CX Json.
The next iteration will give the client the ability to choose which aspects to include, and provide support for more aspects ([https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/CartesianLayoutElement.java] (CartesianLayout), [https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/EdgeAttributesElement.java](EdgeAttributes), [https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/NodeAttributesElement.java](NodeAttributes), ...)
