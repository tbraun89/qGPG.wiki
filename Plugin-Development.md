# Basics

A Plugin is a Qt Library using some special Macros, you can find some general information in the [Qt5 Documentation](http://doc.qt.io/qt-5/qtplugin.html).

## Basic Plugin profile

    QT       += core widgets
    TARGET    = $$qtLibraryTarget(plugin-name)
    TEMPLATE  = lib
    CONFIG   += c++11 largefile plugin
    LIBS     += -lqGPG

## Simple Plugin definition

    #include "plugin/[...]interface.h"

    #include <QObject>
    #include <QtPlugin>

    class MyPlugin : public QObject, [...]Interface
    {
        Q_OBJECT
        Q_PLUGIN_METADATA(IID [...]Interface_iid FILE "my-plugin.json")
        Q_INTERFACES([...]Interface)

    public:
        int interfaceFunction() Q_DECL_OVERRIDE;
    };

## my-plugin.json

    {
      "name":        "My Plugin",
      "author":      "John Doe",
      "website":     "https://my-plugin.com",
      "version":     "1.0",
      "description": "A short plugin description."
    }