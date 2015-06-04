## Definitions

### Aspect

An Aspect is the set of all Aspect Elements of the same type found in a CX stream.

### Aspect Fragment

An Aspect Fragment is a subset of the Aspect Elements found in an Aspect.

### Aspect Element

An Aspect Element is a single element of an Aspect. For example, a Edge Aspect Element is an Aspect Element with three data fields: id, source, and target.

## A note about the order of Aspect Fragments

It is important to keep in mind that Aspect Fragments **can appear in any order**, and that Aspect Fragments can be broken up into smaller Aspect Fragments and can intermixed with Aspect Fragments of different types (e.g [node 3, node 1], [edge 2], [node 2], [edge 1], …”). 


## Representation of Aspects Elements in Java

Each Aspect Element (such as a single node, edge, node attributes) is represented by its own class, implementing the [AspectElement](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/AspectElement.java) interface (which currently only enforces one method: `String getAspectName()`). 

## Writing of Aspect Fragments to an OutputStream

Each AspectElement class has its corresponding FragmentWriter class (e.g. [EdgesFragmentWriter](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/EdgesFragmentWriter.java)) implementing [AspectFragmentWriter](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/AspectFragmentWriter.java) interface, which enforces a `public write(final List<AspectElement> elements) throws IOException` method. FragmentWriters write to an underlying stream-based Json writer (based on Jackson-FasterXML library). 

FragmentWriters are currently used like this:

    // Creating two EdgesElements elements as example:
    List<AspectElement> edges = new ArrayList<AspectElement>();
    edges.add(new EdgesElement("0", "f0", "t0"));
    edges.add(new EdgesElement("1", "f1", "t1"));

    OutputStream out = new ByteArrayOutputStream();
    JsonWriter jw = JsonWriter.createInstance(out);

    EdgesFragmentWriter efw = EdgesFragmentWriter.createInstance();

    jw.start();
    efw.write(edges, jw);
    // “write” of other aspect fragment writers would be called here...
    jw.end();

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