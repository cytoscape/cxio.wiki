## Definitions

### Aspect

An Aspect is the set of all Aspect Elements of the same type found in a CX stream.

### Aspect Fragment

An Aspect Fragment is a subset of all Aspect Elements found in an Aspect.

### Aspect Element

An Aspect Element is a single element of an Aspect. For example, a Edge Aspect Element is an Aspect Element with three data fields: id, source, and target.

## Representation of Aspects Elements

Each Aspect Element (such as a single node, edge, node attributes) is represented by its own class, implementing the [AspectElement](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/AspectElement.java) interface (which currently only enforces one method: `String getAspectName()`). 


## Writing of Aspect Fragments to an OutputStream

Each AspectElement class has its corresponding FragmentWriter class (e.g. [EdgesFragmentWriter](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/EdgesFragmentWriter.java)) implementing [AspectFragmentWriter](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/AspectFragmentWriter.java) interface, which enforces a `write(final List<AspectElement> elements)` method. FragmentWriters write to an underlying stream-based Json writer (based on Jackson-FasterXML library). 

FragmentWriters are currently used like this:

    // Creating two EdgesElements elements as example:
    List<AspectElement> edges = new ArrayList<AspectElement>();
    edges.add(new EdgesElement("0", "f0", "t0"));
    edges.add(new EdgesElement("1", "f1", "t1"));

    OutputStream out = new ByteArrayOutputStream();
    JsonWriter jw = JsonWriter.createInstance(out);

    EdgesFragmentWriter eaw = EdgesFragmentWriter.createInstance(jw);

    jw.start();
    eaw.write(edges);
    // “write” of other aspect fragment writers would be called here...
    jw.end();

    System.out.println(out.toString());


## Reading of Aspect Fragments from an InputStream

Each Aspect Element has a corresponding AspectFragmentReader which is responsible for converting a CX formatted stream into a list of appropriate Aspect Elements (a Aspect Fragment). The [AspectFragmentReader](https://github.com/cmzmasek/cxio/blob/master/cxio/src/cxio/AspectFragmentReader.java) interface stipulates a `public List<AspectElement> readAspectFragment(final JsonParser jp) throws IOException` method. 

Currently, Aspects can be read like this:

Set<AspectHandler> handlers = AspectManager.createInstance().getAvailableAspectHandlers();

CxParser p = CxParser.createInstance(cx_input, handlers);
// "cx_input" could be a URL, String, File, or InputStream 

while (p.hasNext()) {
    List<Aspect> aspects = p.getNext();
    if (!aspects.isEmpty()) {
        String aspect_name = aspects.get(0).getAspectName();
        // Do something with "aspects"
    }
}