---
permalink: /0.18/nfd/v1alpha1/nodeFeatureRule/
---

# nfd.v1alpha1.nodeFeatureRule

"NodeFeatureRule resource specifies a configuration for feature-based\ncustomization of node objects, such as node labeling."

## Index

* [`fn new(name)`](#fn-new)
* [`obj metadata`](#obj-metadata)
  * [`fn withAnnotations(annotations)`](#fn-metadatawithannotations)
  * [`fn withAnnotationsMixin(annotations)`](#fn-metadatawithannotationsmixin)
  * [`fn withClusterName(clusterName)`](#fn-metadatawithclustername)
  * [`fn withCreationTimestamp(creationTimestamp)`](#fn-metadatawithcreationtimestamp)
  * [`fn withDeletionGracePeriodSeconds(deletionGracePeriodSeconds)`](#fn-metadatawithdeletiongraceperiodseconds)
  * [`fn withDeletionTimestamp(deletionTimestamp)`](#fn-metadatawithdeletiontimestamp)
  * [`fn withFinalizers(finalizers)`](#fn-metadatawithfinalizers)
  * [`fn withFinalizersMixin(finalizers)`](#fn-metadatawithfinalizersmixin)
  * [`fn withGenerateName(generateName)`](#fn-metadatawithgeneratename)
  * [`fn withGeneration(generation)`](#fn-metadatawithgeneration)
  * [`fn withLabels(labels)`](#fn-metadatawithlabels)
  * [`fn withLabelsMixin(labels)`](#fn-metadatawithlabelsmixin)
  * [`fn withName(name)`](#fn-metadatawithname)
  * [`fn withNamespace(namespace)`](#fn-metadatawithnamespace)
  * [`fn withOwnerReferences(ownerReferences)`](#fn-metadatawithownerreferences)
  * [`fn withOwnerReferencesMixin(ownerReferences)`](#fn-metadatawithownerreferencesmixin)
  * [`fn withResourceVersion(resourceVersion)`](#fn-metadatawithresourceversion)
  * [`fn withSelfLink(selfLink)`](#fn-metadatawithselflink)
  * [`fn withUid(uid)`](#fn-metadatawithuid)
* [`obj spec`](#obj-spec)
  * [`fn withRules(rules)`](#fn-specwithrules)
  * [`fn withRulesMixin(rules)`](#fn-specwithrulesmixin)
  * [`obj spec.rules`](#obj-specrules)
    * [`fn withAnnotations(annotations)`](#fn-specruleswithannotations)
    * [`fn withAnnotationsMixin(annotations)`](#fn-specruleswithannotationsmixin)
    * [`fn withExtendedResources(extendedResources)`](#fn-specruleswithextendedresources)
    * [`fn withExtendedResourcesMixin(extendedResources)`](#fn-specruleswithextendedresourcesmixin)
    * [`fn withLabels(labels)`](#fn-specruleswithlabels)
    * [`fn withLabelsMixin(labels)`](#fn-specruleswithlabelsmixin)
    * [`fn withLabelsTemplate(labelsTemplate)`](#fn-specruleswithlabelstemplate)
    * [`fn withMatchAny(matchAny)`](#fn-specruleswithmatchany)
    * [`fn withMatchAnyMixin(matchAny)`](#fn-specruleswithmatchanymixin)
    * [`fn withMatchFeatures(matchFeatures)`](#fn-specruleswithmatchfeatures)
    * [`fn withMatchFeaturesMixin(matchFeatures)`](#fn-specruleswithmatchfeaturesmixin)
    * [`fn withName(name)`](#fn-specruleswithname)
    * [`fn withTaints(taints)`](#fn-specruleswithtaints)
    * [`fn withTaintsMixin(taints)`](#fn-specruleswithtaintsmixin)
    * [`fn withVars(vars)`](#fn-specruleswithvars)
    * [`fn withVarsMixin(vars)`](#fn-specruleswithvarsmixin)
    * [`fn withVarsTemplate(varsTemplate)`](#fn-specruleswithvarstemplate)
    * [`obj spec.rules.matchAny`](#obj-specrulesmatchany)
      * [`fn withMatchFeatures(matchFeatures)`](#fn-specrulesmatchanywithmatchfeatures)
      * [`fn withMatchFeaturesMixin(matchFeatures)`](#fn-specrulesmatchanywithmatchfeaturesmixin)
      * [`obj spec.rules.matchAny.matchFeatures`](#obj-specrulesmatchanymatchfeatures)
        * [`fn withFeature(feature)`](#fn-specrulesmatchanymatchfeatureswithfeature)
        * [`fn withMatchExpressions(matchExpressions)`](#fn-specrulesmatchanymatchfeatureswithmatchexpressions)
        * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specrulesmatchanymatchfeatureswithmatchexpressionsmixin)
        * [`obj spec.rules.matchAny.matchFeatures.matchName`](#obj-specrulesmatchanymatchfeaturesmatchname)
          * [`fn withOp(op)`](#fn-specrulesmatchanymatchfeaturesmatchnamewithop)
          * [`fn withType(type)`](#fn-specrulesmatchanymatchfeaturesmatchnamewithtype)
          * [`fn withValue(value)`](#fn-specrulesmatchanymatchfeaturesmatchnamewithvalue)
          * [`fn withValueMixin(value)`](#fn-specrulesmatchanymatchfeaturesmatchnamewithvaluemixin)
    * [`obj spec.rules.matchFeatures`](#obj-specrulesmatchfeatures)
      * [`fn withFeature(feature)`](#fn-specrulesmatchfeatureswithfeature)
      * [`fn withMatchExpressions(matchExpressions)`](#fn-specrulesmatchfeatureswithmatchexpressions)
      * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specrulesmatchfeatureswithmatchexpressionsmixin)
      * [`obj spec.rules.matchFeatures.matchName`](#obj-specrulesmatchfeaturesmatchname)
        * [`fn withOp(op)`](#fn-specrulesmatchfeaturesmatchnamewithop)
        * [`fn withType(type)`](#fn-specrulesmatchfeaturesmatchnamewithtype)
        * [`fn withValue(value)`](#fn-specrulesmatchfeaturesmatchnamewithvalue)
        * [`fn withValueMixin(value)`](#fn-specrulesmatchfeaturesmatchnamewithvaluemixin)
    * [`obj spec.rules.taints`](#obj-specrulestaints)
      * [`fn withEffect(effect)`](#fn-specrulestaintswitheffect)
      * [`fn withKey(key)`](#fn-specrulestaintswithkey)
      * [`fn withTimeAdded(timeAdded)`](#fn-specrulestaintswithtimeadded)
      * [`fn withValue(value)`](#fn-specrulestaintswithvalue)

## Fields

### fn new

```ts
new(name)
```

new returns an instance of NodeFeatureRule

## obj metadata

"ObjectMeta is metadata that all persisted resources must have, which includes all objects users must create."

### fn metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations is an unstructured key value map stored with a resource that may be set by external tools to store and retrieve arbitrary metadata. They are not queryable and should be preserved when modifying objects. More info: http://kubernetes.io/docs/user-guide/annotations"

### fn metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations is an unstructured key value map stored with a resource that may be set by external tools to store and retrieve arbitrary metadata. They are not queryable and should be preserved when modifying objects. More info: http://kubernetes.io/docs/user-guide/annotations"

**Note:** This function appends passed data to existing values

### fn metadata.withClusterName

```ts
withClusterName(clusterName)
```

"The name of the cluster which the object belongs to. This is used to distinguish resources with same name and namespace in different clusters. This field is not set anywhere right now and apiserver is going to ignore it if set in create or update request."

### fn metadata.withCreationTimestamp

```ts
withCreationTimestamp(creationTimestamp)
```

"Time is a wrapper around time.Time which supports correct marshaling to YAML and JSON.  Wrappers are provided for many of the factory methods that the time package offers."

### fn metadata.withDeletionGracePeriodSeconds

```ts
withDeletionGracePeriodSeconds(deletionGracePeriodSeconds)
```

"Number of seconds allowed for this object to gracefully terminate before it will be removed from the system. Only set when deletionTimestamp is also set. May only be shortened. Read-only."

### fn metadata.withDeletionTimestamp

```ts
withDeletionTimestamp(deletionTimestamp)
```

"Time is a wrapper around time.Time which supports correct marshaling to YAML and JSON.  Wrappers are provided for many of the factory methods that the time package offers."

### fn metadata.withFinalizers

```ts
withFinalizers(finalizers)
```

"Must be empty before the object is deleted from the registry. Each entry is an identifier for the responsible component that will remove the entry from the list. If the deletionTimestamp of the object is non-nil, entries in this list can only be removed. Finalizers may be processed and removed in any order.  Order is NOT enforced because it introduces significant risk of stuck finalizers. finalizers is a shared field, any actor with permission can reorder it. If the finalizer list is processed in order, then this can lead to a situation in which the component responsible for the first finalizer in the list is waiting for a signal (field value, external system, or other) produced by a component responsible for a finalizer later in the list, resulting in a deadlock. Without enforced ordering finalizers are free to order amongst themselves and are not vulnerable to ordering changes in the list."

### fn metadata.withFinalizersMixin

```ts
withFinalizersMixin(finalizers)
```

"Must be empty before the object is deleted from the registry. Each entry is an identifier for the responsible component that will remove the entry from the list. If the deletionTimestamp of the object is non-nil, entries in this list can only be removed. Finalizers may be processed and removed in any order.  Order is NOT enforced because it introduces significant risk of stuck finalizers. finalizers is a shared field, any actor with permission can reorder it. If the finalizer list is processed in order, then this can lead to a situation in which the component responsible for the first finalizer in the list is waiting for a signal (field value, external system, or other) produced by a component responsible for a finalizer later in the list, resulting in a deadlock. Without enforced ordering finalizers are free to order amongst themselves and are not vulnerable to ordering changes in the list."

**Note:** This function appends passed data to existing values

### fn metadata.withGenerateName

```ts
withGenerateName(generateName)
```

"GenerateName is an optional prefix, used by the server, to generate a unique name ONLY IF the Name field has not been provided. If this field is used, the name returned to the client will be different than the name passed. This value will also be combined with a unique suffix. The provided value has the same validation rules as the Name field, and may be truncated by the length of the suffix required to make the value unique on the server.\n\nIf this field is specified and the generated name exists, the server will NOT return a 409 - instead, it will either return 201 Created or 500 with Reason ServerTimeout indicating a unique name could not be found in the time allotted, and the client should retry (optionally after the time indicated in the Retry-After header).\n\nApplied only if Name is not specified. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#idempotency"

### fn metadata.withGeneration

```ts
withGeneration(generation)
```

"A sequence number representing a specific generation of the desired state. Populated by the system. Read-only."

### fn metadata.withLabels

```ts
withLabels(labels)
```

"Map of string keys and values that can be used to organize and categorize (scope and select) objects. May match selectors of replication controllers and services. More info: http://kubernetes.io/docs/user-guide/labels"

### fn metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Map of string keys and values that can be used to organize and categorize (scope and select) objects. May match selectors of replication controllers and services. More info: http://kubernetes.io/docs/user-guide/labels"

**Note:** This function appends passed data to existing values

### fn metadata.withName

```ts
withName(name)
```

"Name must be unique within a namespace. Is required when creating resources, although some resources may allow a client to request the generation of an appropriate name automatically. Name is primarily intended for creation idempotence and configuration definition. Cannot be updated. More info: http://kubernetes.io/docs/user-guide/identifiers#names"

### fn metadata.withNamespace

```ts
withNamespace(namespace)
```

"Namespace defines the space within which each name must be unique. An empty namespace is equivalent to the \"default\" namespace, but \"default\" is the canonical representation. Not all objects are required to be scoped to a namespace - the value of this field for those objects will be empty.\n\nMust be a DNS_LABEL. Cannot be updated. More info: http://kubernetes.io/docs/user-guide/namespaces"

### fn metadata.withOwnerReferences

```ts
withOwnerReferences(ownerReferences)
```

"List of objects depended by this object. If ALL objects in the list have been deleted, this object will be garbage collected. If this object is managed by a controller, then an entry in this list will point to this controller, with the controller field set to true. There cannot be more than one managing controller."

### fn metadata.withOwnerReferencesMixin

```ts
withOwnerReferencesMixin(ownerReferences)
```

"List of objects depended by this object. If ALL objects in the list have been deleted, this object will be garbage collected. If this object is managed by a controller, then an entry in this list will point to this controller, with the controller field set to true. There cannot be more than one managing controller."

**Note:** This function appends passed data to existing values

### fn metadata.withResourceVersion

```ts
withResourceVersion(resourceVersion)
```

"An opaque value that represents the internal version of this object that can be used by clients to determine when objects have changed. May be used for optimistic concurrency, change detection, and the watch operation on a resource or set of resources. Clients must treat these values as opaque and passed unmodified back to the server. They may only be valid for a particular resource or set of resources.\n\nPopulated by the system. Read-only. Value must be treated as opaque by clients and . More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#concurrency-control-and-consistency"

### fn metadata.withSelfLink

```ts
withSelfLink(selfLink)
```

"SelfLink is a URL representing this object. Populated by the system. Read-only.\n\nDEPRECATED Kubernetes will stop propagating this field in 1.20 release and the field is planned to be removed in 1.21 release."

### fn metadata.withUid

```ts
withUid(uid)
```

"UID is the unique in time and space value for this object. It is typically generated by the server on successful creation of a resource and is not allowed to change on PUT operations.\n\nPopulated by the system. Read-only. More info: http://kubernetes.io/docs/user-guide/identifiers#uids"

## obj spec

"Spec defines the rules to be evaluated."

### fn spec.withRules

```ts
withRules(rules)
```

"Rules is a list of node customization rules."

### fn spec.withRulesMixin

```ts
withRulesMixin(rules)
```

"Rules is a list of node customization rules."

**Note:** This function appends passed data to existing values

## obj spec.rules

"Rules is a list of node customization rules."

### fn spec.rules.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to create if the rule matches."

### fn spec.rules.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to create if the rule matches."

**Note:** This function appends passed data to existing values

### fn spec.rules.withExtendedResources

```ts
withExtendedResources(extendedResources)
```

"ExtendedResources to create if the rule matches."

### fn spec.rules.withExtendedResourcesMixin

```ts
withExtendedResourcesMixin(extendedResources)
```

"ExtendedResources to create if the rule matches."

**Note:** This function appends passed data to existing values

### fn spec.rules.withLabels

```ts
withLabels(labels)
```

"Labels to create if the rule matches."

### fn spec.rules.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to create if the rule matches."

**Note:** This function appends passed data to existing values

### fn spec.rules.withLabelsTemplate

```ts
withLabelsTemplate(labelsTemplate)
```

"LabelsTemplate specifies a template to expand for dynamically generating\nmultiple labels. Data (after template expansion) must be keys with an\noptional value (<key>[=<value>]) separated by newlines."

### fn spec.rules.withMatchAny

```ts
withMatchAny(matchAny)
```

"MatchAny specifies a list of matchers one of which must match."

### fn spec.rules.withMatchAnyMixin

```ts
withMatchAnyMixin(matchAny)
```

"MatchAny specifies a list of matchers one of which must match."

**Note:** This function appends passed data to existing values

### fn spec.rules.withMatchFeatures

```ts
withMatchFeatures(matchFeatures)
```

"MatchFeatures specifies a set of matcher terms all of which must match."

### fn spec.rules.withMatchFeaturesMixin

```ts
withMatchFeaturesMixin(matchFeatures)
```

"MatchFeatures specifies a set of matcher terms all of which must match."

**Note:** This function appends passed data to existing values

### fn spec.rules.withName

```ts
withName(name)
```

"Name of the rule."

### fn spec.rules.withTaints

```ts
withTaints(taints)
```

"Taints to create if the rule matches."

### fn spec.rules.withTaintsMixin

```ts
withTaintsMixin(taints)
```

"Taints to create if the rule matches."

**Note:** This function appends passed data to existing values

### fn spec.rules.withVars

```ts
withVars(vars)
```

"Vars is the variables to store if the rule matches. Variables do not\ndirectly inflict any changes in the node object. However, they can be\nreferenced from other rules enabling more complex rule hierarchies,\nwithout exposing intermediary output values as labels."

### fn spec.rules.withVarsMixin

```ts
withVarsMixin(vars)
```

"Vars is the variables to store if the rule matches. Variables do not\ndirectly inflict any changes in the node object. However, they can be\nreferenced from other rules enabling more complex rule hierarchies,\nwithout exposing intermediary output values as labels."

**Note:** This function appends passed data to existing values

### fn spec.rules.withVarsTemplate

```ts
withVarsTemplate(varsTemplate)
```

"VarsTemplate specifies a template to expand for dynamically generating\nmultiple variables. Data (after template expansion) must be keys with an\noptional value (<key>[=<value>]) separated by newlines."

## obj spec.rules.matchAny

"MatchAny specifies a list of matchers one of which must match."

### fn spec.rules.matchAny.withMatchFeatures

```ts
withMatchFeatures(matchFeatures)
```

"MatchFeatures specifies a set of matcher terms all of which must match."

### fn spec.rules.matchAny.withMatchFeaturesMixin

```ts
withMatchFeaturesMixin(matchFeatures)
```

"MatchFeatures specifies a set of matcher terms all of which must match."

**Note:** This function appends passed data to existing values

## obj spec.rules.matchAny.matchFeatures

"MatchFeatures specifies a set of matcher terms all of which must match."

### fn spec.rules.matchAny.matchFeatures.withFeature

```ts
withFeature(feature)
```

"Feature is the name of the feature set to match against."

### fn spec.rules.matchAny.matchFeatures.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"MatchExpressions is the set of per-element expressions evaluated. These\nmatch against the value of the specified elements."

### fn spec.rules.matchAny.matchFeatures.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"MatchExpressions is the set of per-element expressions evaluated. These\nmatch against the value of the specified elements."

**Note:** This function appends passed data to existing values

## obj spec.rules.matchAny.matchFeatures.matchName

"MatchName in an expression that is matched against the name of each\nelement in the feature set."

### fn spec.rules.matchAny.matchFeatures.matchName.withOp

```ts
withOp(op)
```

"Op is the operator to be applied."

### fn spec.rules.matchAny.matchFeatures.matchName.withType

```ts
withType(type)
```

"Type defines the value type for specific operators.\nThe currently supported type is 'version' for Gt,Ge,Lt,Le,GtLt,GeLe operators."

### fn spec.rules.matchAny.matchFeatures.matchName.withValue

```ts
withValue(value)
```

"Value is the list of values that the operand evaluates the input\nagainst. Value should be empty if the operator is Exists, DoesNotExist,\nIsTrue or IsFalse. Value should contain exactly one element if the\noperator is Gt or Lt and exactly two elements if the operator is GtLt.\nIn other cases Value should contain at least one element."

### fn spec.rules.matchAny.matchFeatures.matchName.withValueMixin

```ts
withValueMixin(value)
```

"Value is the list of values that the operand evaluates the input\nagainst. Value should be empty if the operator is Exists, DoesNotExist,\nIsTrue or IsFalse. Value should contain exactly one element if the\noperator is Gt or Lt and exactly two elements if the operator is GtLt.\nIn other cases Value should contain at least one element."

**Note:** This function appends passed data to existing values

## obj spec.rules.matchFeatures

"MatchFeatures specifies a set of matcher terms all of which must match."

### fn spec.rules.matchFeatures.withFeature

```ts
withFeature(feature)
```

"Feature is the name of the feature set to match against."

### fn spec.rules.matchFeatures.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"MatchExpressions is the set of per-element expressions evaluated. These\nmatch against the value of the specified elements."

### fn spec.rules.matchFeatures.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"MatchExpressions is the set of per-element expressions evaluated. These\nmatch against the value of the specified elements."

**Note:** This function appends passed data to existing values

## obj spec.rules.matchFeatures.matchName

"MatchName in an expression that is matched against the name of each\nelement in the feature set."

### fn spec.rules.matchFeatures.matchName.withOp

```ts
withOp(op)
```

"Op is the operator to be applied."

### fn spec.rules.matchFeatures.matchName.withType

```ts
withType(type)
```

"Type defines the value type for specific operators.\nThe currently supported type is 'version' for Gt,Ge,Lt,Le,GtLt,GeLe operators."

### fn spec.rules.matchFeatures.matchName.withValue

```ts
withValue(value)
```

"Value is the list of values that the operand evaluates the input\nagainst. Value should be empty if the operator is Exists, DoesNotExist,\nIsTrue or IsFalse. Value should contain exactly one element if the\noperator is Gt or Lt and exactly two elements if the operator is GtLt.\nIn other cases Value should contain at least one element."

### fn spec.rules.matchFeatures.matchName.withValueMixin

```ts
withValueMixin(value)
```

"Value is the list of values that the operand evaluates the input\nagainst. Value should be empty if the operator is Exists, DoesNotExist,\nIsTrue or IsFalse. Value should contain exactly one element if the\noperator is Gt or Lt and exactly two elements if the operator is GtLt.\nIn other cases Value should contain at least one element."

**Note:** This function appends passed data to existing values

## obj spec.rules.taints

"Taints to create if the rule matches."

### fn spec.rules.taints.withEffect

```ts
withEffect(effect)
```

"Required. The effect of the taint on pods\nthat do not tolerate the taint.\nValid effects are NoSchedule, PreferNoSchedule and NoExecute."

### fn spec.rules.taints.withKey

```ts
withKey(key)
```

"Required. The taint key to be applied to a node."

### fn spec.rules.taints.withTimeAdded

```ts
withTimeAdded(timeAdded)
```

"TimeAdded represents the time at which the taint was added.\nIt is only written for NoExecute taints."

### fn spec.rules.taints.withValue

```ts
withValue(value)
```

"The taint value corresponding to the taint key."