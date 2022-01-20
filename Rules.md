Access to objects is granted through group membership. By default, there is no access.

# Predicate definition

is\_\<modelname\>\_owner can be true for 1 `User`
```
>>> @rules.predicate
>>> def is_object_owner(user, object):
...     return object.owner == user
```

is\_\<modelname\>\_manager or is\_\<modelname\>\_maintainer can be true for 1 `Group`
```
>>> @rules.predicate
>>> def is_object_manager(user, object):
...     return rules.is_group_member(object.managers)
```

## Group

| Permission | Predicates |
|------------|------------|
| Add Group | is_active |
| View Group | is_group_member or is_public_group |
| Change Group | is_group_owner or is_team_manager |
| Delete Group | is_group_owner or is_team_manager |

## Location

| Permission | Predicates |
|------------|------------|
| Add Location | is_active |
| View Location | is_location_owner or is_location_manager or is_location_maintainer or is_public_location |
| Change Location | is_location_owner or is_location_manager |
| Delete Location | is_location_owner or is_location_manager |

## Object

| Permission | Predicates |
|------------|------------|
| Add Object | is_active |
| View Object | is_object_owner or is_object_manager or is object_maintainer |
| Change Object | is_object_owner or is_object_manager |
| Delete Object | is_object_owner or is_object_manager |

## Task

| Permission | Predicates |
|------------|------------|
| Add Task | is_object_owner or is_object_manager  |
| View Task | is_object_owner or is_object_manager or is object_maintainer |
| Change Task | is_object_owner or is_object_manager  |
| Delete Task | is_object_owner or is_object_manager  |

## Log

| Permission | Predicates |
|------------|------------|
| Add Log | is_object_owner or is_object_manager or is_object_maintainer |
| View Log | is_object_owner or is_object_manager or is_object_maintainer |
| Change Log | is_object_owner or is_object_manager |
| Delete Log | is_object_owner or is_object_manager |