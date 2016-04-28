Projection.hpp
```c++
#pragma once

#include "RE\ReEngAppClass.h"
class Projection
{
	double min;
	double max;

	void Project(std::vector<vector3> verts, vector3 axis) {
		if (glm::length(axis) == 0 || verts.size() == 0) {
			return;
		}
		
		vector3 nAxis = glm::normalize(axis);

		min = glm::dot(verts[0], axis);
		max = min;

		std::vector<vector3>::iterator it;
		for (it = verts.begin(); it != verts.end(); ++it) {
			double p = glm::dot(*it, axis);
			if (p > max) {
				max = p;
			} else if (p < min) {
				min = p;
			}
		}
		
	}

public:
	Projection(float min, float max) {
		this->min = min;
		this->max = max;
	};

	Projection(std::vector<vector3> verts, vector3 axis) {
		min = 0;
		max = 0;
		Project(verts, axis);
	}

	~Projection() {

	};

	bool Overlaps(Projection proj) {
		return !(max < proj.min || proj.max < min);
	}
};
```

OBB.hpp
```
struct OBB {

	vector3 position;

	vector3 r;
	vector3 s;
	vector3 t;

	std::vector<vector3> verts;

	std::vector<vector3> GetWorldVerts() {
		std::vector<vector3> worldVerts;
		std::vector<vector3>::iterator it;
		for (it = verts.begin(); it != verts.end(); ++it) {
			worldVerts.push_back((*it) + position);
		}
		return worldVerts;
	}
};
```

Create the OBB
```c++
float fValue = 0.5f;
	//3--2
	//|  |
	//0--1
	std::vector<vector3> box{
		vector3(-fValue, -fValue, fValue), //0
		vector3(fValue, -fValue, fValue), //1
		vector3(fValue, fValue, fValue), //2
		vector3(-fValue, fValue, fValue), //3

		vector3(-fValue, -fValue, -fValue), //4
		vector3(fValue, -fValue, -fValue), //5
		vector3(fValue, fValue, -fValue), //6
		vector3(-fValue, fValue, -fValue) //7
	};

	for (int i = 0; i < 8; i++) {
		box[i] = vector3(ToMatrix4(transform->GetRotation()) * glm::translate(centroid) * glm::scale(size) * glm::scale(transform->GetScale()) * vector4(box[i], 1));
	}

	obb.verts = box;

	obb.r = obb.verts[1] - obb.verts[0];
	obb.s = obb.verts[3] - obb.verts[0];
	obb.t = obb.verts[0] - obb.verts[4];
```

Check SAT
```c++
vector3 r1 = obb.r;
vector3 s1 = obb.s;
vector3 t1 = obb.t;

OBB obb2 = a_pOther->obb;
vector3 r2 = obb2.r;
vector3 s2 = obb2.s;
vector3 t2 = obb2.t;

vector3 axes[] = {
	//Normals of OBB1
	glm::cross(r1, s1),
	glm::cross(r1, t1),
	glm::cross(s1, t1),
	//Normals of OBB2
	glm::cross(r2, s2),
	glm::cross(r2, t2),
	glm::cross(s2, t2),
	//Normals between OBB1 & 2
	glm::cross(r1, r2),
	glm::cross(r1, s2),
	glm::cross(r1, t2),
	glm::cross(s1, r2),
	glm::cross(s1, s2),
	glm::cross(s1, t2),
	glm::cross(t1, r2),
	glm::cross(t1, s2),
	glm::cross(t1, t2),
};

for (int i = 0; i < 15; i++) {
if (glm::length(axes[i]) == 0)
	continue;

	Projection proj1 = Projection(obb.GetWorldVerts(), axes[i]);
	Projection proj2 = Projection(a_pOther->obb.GetWorldVerts(), axes[i]);

	if (!proj1.Overlaps(proj2)) {
		return false;
	}
}
```