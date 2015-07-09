# Version Controlled Database with Django

```
from django.db import models

import reversion

class BaseModelManager(models.Manager):
    def deleted(self):
        return reversion.get_deleted(self.model)

class BaseModel(models.Model):
    objects = BaseModelManager()

    # this is not needed if small_image is created at set_image
    def save(self, *args, **kwargs):
        with reversion.create_revision():
            super(BaseModel, self).save(*args, **kwargs)

    @property
    def created(self):
        return self.versions().last().revision.date_created
        
    @property
    def updated(self):
        return self.versions().first().revision.date_created

    def versions(self):
        return reversion.get_for_object(self)

    class Meta:
        abstract = True
```