Larky support for XML/XPath functionality is based in xml.etree.ElementTree(https://docs.python.org/3/library/xml.etree.elementtree.html#module-xml.etree.ElementTree) lib. Please see documentation for a more detailed method breakdown.

Examples of supported methods:
```python
load("@stdlib//builtins", "builtins")
load("@stdlib//io/StringIO", "StringIO")
load("@stdlib//larky", "larky")
load("@stdlib//types", "types")
load("@stdlib//operator", operator="operator")
load("@stdlib//unittest", "unittest")
load("@stdlib//xml/etree/ElementTree", ElementTree="ElementTree")
load("@vendor//asserts", "asserts")
load("@vendor//elementtree/SimpleXMLTreeBuilder", SimpleXMLTreeBuilder="SimpleXMLTreeBuilder")

    parser = SimpleXMLTreeBuilder.TreeBuilder()
    f = StringIO('<doc level="A"><one level="B">One</one><two level="B">Two</two>hm<three>Three</three></doc>')
    tree = ElementTree.parse(f, parser=parser)
    root = tree.getroot()
    asserts.eq(3, operator.length_hint(root))
    asserts.eq('one', operator.getitem(root, 0).tag)
    asserts.eq('two', operator.getitem(root, 1).tag)
    asserts.eq('three', operator.getitem(root, 2).tag)
    # get top-level elements and children
    asserts.eq(1, len(root.findall(".")))
    asserts.eq(3, len(root.findall("./")))
    asserts.eq(3, len(root.findall("./*")))
    # get basic expression with tag and text
    asserts.eq('one', root.findall("./one")[0].tag)
    asserts.eq('One', root.findall("./one")[0].text)
    # get attrib
    asserts.eq('A', root.findall(".")[0].attrib['level'])


    parser = SimpleXMLTreeBuilder.TreeBuilder()
    f = StringIO('<data><actress name="Jenny"><tv>5</tv><born>1989</born></actress><actor name="Tim"><tv>3</tv><born>1990</born></actor><actor name="John"><film>8</film><born>1984</born></actor></data>')
    tree = ElementTree.parse(f, parser=parser)
    root = tree.getroot()
    asserts.eq(3, operator.length_hint(root))
    asserts.eq('one', operator.getitem(root, 0).tag)
    asserts.eq('two', operator.getitem(root, 1).tag)
    asserts.eq('three', operator.getitem(root, 2).tag)
    # get grand-children
    asserts.eq(4, len(root.findall("./actor/*")))
    asserts.eq('5', root.findall("./actress/tv")[0].text)
    # get all descendant
    asserts.eq(9, len(root.findall(".//")))
    asserts.eq(2, len(root.findall(".//tv")))
    asserts.eq(4, len(root.findall("./actor//")))
    asserts.eq(0, len(root.findall("./actress//film")))
    # get children in certain position
    asserts.eq(0, len(root.findall(".//tv[2]")))
    asserts.eq(2, len(root.findall(".//tv[1]")))
    asserts.eq(1, len(root.findall("./actress[1]")))
    asserts.eq('1984', root.findall("./actor[2]/born")[0].text)
    asserts.eq('8', root.findall("./actor/film[1]")[0].text)
```