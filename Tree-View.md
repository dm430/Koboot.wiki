
kb.TreeNode = function (data, children) {
  var self = this;

  console.log(children);

  self.childNodes = children || ko.observableArray();

  self.isExpanded = ko.observable(false);

  self.canExpand = ko.computed(function () {
    return self.childNodes().length > 0;
  });

  self.toggle = function () {
    self.isExpanded(!self.isExpanded());
  }
  
  if (data instanceof Object) {
    ko.mapping.fromJS(data, childMapping, self);
  } else {
    self.displayText = data;
  }
}