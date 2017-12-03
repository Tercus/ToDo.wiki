# Tidbits

It's not always obvious how things work, so I'll write down some things that worked.

## Save a complete node

Sometimes you don't just want the name of the node or the contents of it, but you want the whole thing. To do that, you can do the following:

    QString str;
    QTextStream stream(&str);
    node.save(stream, QDomNode::CDATASectionNode /* = 4 */);
    qDebug() << str;


## QDomDocument structure

I found a nice explanation on QDomDocument structure [right here](https://techbase.kde.org/Development/Tutorials/QtDOM_Tutorial)
> * elements: they are of the form `<tagname>...</tagname>`
> * attributes: they are attributes inside element tags: `<tagname attribute=value>`
> * text nodes: the text content of element tags, the text between `<tagname>` and `</tagname>`
> * processing instructions: they tell the xml parser / transformer / viewer how to interpret something, their form is `<? instruction attribute=value ?>`
> * comments: `<!-- comment -->`
> * document type: specifies the type of the document (e.g. html 4 transitional), its form is `<!DOCTYPE name >`