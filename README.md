"""학생 데이터를 표현하는 모듈."""

from dataclasses import dataclass, field


@dataclass
class Student:
    """학생 한 명의 정보와 과목별 점수를 담는 클래스."""

    student_id: str
    name: str
    scores: dict[str, int] = field(default_factory=dict)

    def add_score(self, subject: str, score: int) -> None:
        """과목 점수를 추가하거나 수정한다."""
        if not 0 <= score <= 100:
            raise ValueError("점수는 0~100 사이여야 합니다.")
        self.scores[subject] = score

    def to_dict(self) -> dict:
        return {
            "student_id": self.student_id,
            "name": self.name,
            "scores": self.scores,
        }

    @classmethod
    def from_dict(cls, data: dict) -> "Student":
        return cls(
            student_id=data["student_id"],
            name=data["name"],
            scores=dict(data.get("scores", {})),
        )
