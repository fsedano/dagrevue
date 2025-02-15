<template>
  <div></div>
</template>

<script>
import * as d3 from "d3";
import dagreD3 from "dagre-d3";
import tippy from "tippy.js";
import "tippy.js/dist/tippy.css";

export default {
  mounted() {
    this.render();
  },
  methods: {
    render() {
      var nodes = [
        { id: "A", label: "A"},
        { id: "B", label: "B"},
        { id: "B1.error", label: "B1"},
        { id: "B2", label: "B2"},
        { id: "C", label: "C"},
        
      ];
      var edges = [
        { from: "A", to: "B" },
        { from: "B", to: "B1.error" },
        { from: "B", to: "B2" },
        { from: "B1.error", to: "C" },
        { from: "B2", to: "C" },

      ];

      var g = new dagreD3.graphlib.Graph().setGraph({});
      g.graph().rankDir = 'LR';
      nodes.forEach(function(node) {
        g.setNode(node.id, { label: node.label });
        if (node.id.indexOf("error") === -1) {
          g.node(node.id).style = "fill: #7f7";
        } else {
          g.node(node.id).style = "fill: #f77";
        }
      });
      edges.forEach(function(edge) {
        g.setEdge(edge.from, edge.to, { label: "" });
      });

      g.nodes().forEach(function(v) {
        var node = g.node(v);
        node.rx = node.ry = 5;
      });

      var svg = d3
          .select(this.$el)
          .append("svg")
          .attr("width", document.body.clientWidth - 50)
          .attr("height", 600),
        inner = svg.append("g");
      // Set up zoom support
      var zoom = d3.zoom().on("zoom", function() {
        inner.attr("transform", d3.event.transform);
      });
      svg.call(zoom);

      var render = new dagreD3.render();
      render(inner, g);

      inner
        .selectAll("g.node")
        .attr("title", function(v) {
          return "hello world";
        })
        .each(function(v) {
          tippy(this, {
            content: v,
            interactive: true,
            allowHTML: true,
            appendTo: document.body
          });
        });

      var initialScale = 0.65;
      svg.call(
        zoom.transform,
        d3.zoomIdentity
          .translate(
            (svg.attr("width") - g.graph().width * initialScale) / 2,
            20
          )
          .scale(initialScale)
      );

      svg.attr("height", g.graph().height * initialScale + 40);
    }
  }
};
</script>


<style>
h1,
svg {
  text-align: center;
}

svg {
  display: block;
  margin: auto;
  border: 1px solid #ccc;
}

.node rect {
  stroke: #333;
  fill: #fff;
}

.edgePath path {
  stroke: #333;
  fill: #333;
  stroke-width: 1.5px;
}
</style>
