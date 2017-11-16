# Tidbits

It's not always obvious how things work, so I'll write down some things that worked.

## Save a complete node

Sometimes you don't just want the name of the node or the contents of it, but you want the whole thing. To do that, you can do the following:

    QString str;
    QTextStream stream(&str);
    node.save(stream, QDomNode::CDATASectionNode /* = 4 */);
    qDebug() << str;