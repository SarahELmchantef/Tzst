# Tzst

import unittest
from unittest.mock import MagicMock, patch

# Simulation des dépendances externes
with patch.dict("sys.modules", {
    "requests": MagicMock(),
    "dotenv": MagicMock(),
    "match_config": MagicMock(),
}):
    from service_now import ServiceNow


class TestSatisfaction(unittest.TestCase):

    def setUp(self):
        self.snow = ServiceNow()
        self.snow._make_request = MagicMock(
            return_value={
                "result": [{"display_value": "INC_TEST"}]
            }
        )

    def create_ticket(self, satisfaction):
        self.snow.create_ticket_snow_auto(
            short_desc="Test",
            description="Test satisfaction",
            category="Unknown",
            business_service="Test",
            service_offering="Test",
            subcategory="Test",
            impact=2,
            urgency=2,
            priority=2,
            severity=2,
            kb="",
            uid="TEST",
            assignment_group="TEST",
            resolution_note="Test resolution",
            satisfaction=satisfaction,
        )

        return self.snow._make_request.call_args.kwargs["json"]

    def test_satisfaite(self):
        data = self.create_ticket("Satisfaisante")
        self.assertEqual(
            data["u_close_code"],
            "Resolved - Fixed Without Action"
        )

    def test_non_satisfaite(self):
        data = self.create_ticket("Non satisfaisante")
        self.assertEqual(
            data["u_close_code"],
            "Not Resolved - Not Reproducible"
        )

    def test_sans_satisfaction(self):
        data = self.create_ticket(None)
        self.assertEqual(
            data["u_close_code"],
            "Resolved - Fixed Without Action"
        )

    def test_resolution_notes(self):
        for satisfaction in ("Satisfaisante", "Non satisfaisante"):
            data = self.create_ticket(satisfaction)
            self.assertEqual(
                data["u_close_notes"],
                "Query treated by MIA Agent \n\n"
                " Reason for this cluster : Test resolution"
            )


if __name__ == "__main__":
    unittest.main()
