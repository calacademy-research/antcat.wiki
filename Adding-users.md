To send an invitation to a user, use the ``invite!`` class method. ``:email`` must be present in the ``parameters`` hash. You can also include other attributes in the hash. The record will not be validated.

``User.invite!(email: "new_user@example.com", name: "John Doe")``

An invitation email will be sent to new_user@example.com.